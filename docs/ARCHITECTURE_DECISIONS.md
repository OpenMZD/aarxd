# aarxd Architecture & Open Design Decisions

This document tracks the core architectural questions that need clear answers before (or early in) implementation so `aarxd` integrates cleanly with [`cprxd`](https://github.com/OpenMZD/cprxd) and host infotainment OSes on constrained Linux head units.

---

## ADR-01: Multi-Device Coexistence & Apple/Android Handoff

### Context
A single vehicle commonly serves multiple drivers or passengers carrying both iPhones (CarPlay via `cprxd`) and Android phones (Android Auto via `aarxd`), presented inside one unified host **Devices** menu (pair, connect, switch, forget/unpair). On typical embedded head units, both protocols share a single combo Wi-Fi + Bluetooth radio (`hci0` + one 2.4 GHz SoftAP `wlan0`).

### Guiding Invariant
**Bluetooth adapter state and SoftAP lifecycle must be host-arbitrated, never daemon-owned.**
Two sidecars must never fight over BlueZ `Powered`/`Discoverable`/`Pairable`, `hostapd`, or `hci0` pairing mode.

### Open Questions to Decide
1. **Unified Devices list & bond ownership:**
   - BlueZ holds the canonical Bluetooth bond table (`Paired=true`), while each sidecar tracks protocol-specific session keys or preferences.
   - How should the host tag each paired Bluetooth MAC as CarPlay, Android Auto, or dual/unknown (for example, SDP/GATT/UUID probing on first connect vs. explicit capability registration from whichever sidecar completes handshake)?
   - When the user clicks **Forget Device** in the host Devices menu, the host removes the BlueZ bond and fans out `ForgetDevice { mac }` to both `cprxd` and `aarxd`. Are there any Android Auto specific pairing artifacts (TLS certs, wireless token cache) that must be purged atomically on forget?
2. **Auto-connect arbitration when both an iPhone and an Android phone are in the car:**
   - Should the host use MRU (most recently connected phone), an explicit user-selected primary/favorite device, or a race with first-to-complete winning?
   - How do we prevent the non-selected sidecar from initiating background RFCOMM/iAP2/mDNS connects while the other sidecar owns the active session? (Likely answer: an explicit host IPC command such as `SetAutoConnectEnabled { enabled }` or `SetActiveTarget { mac | None }`.)
3. **Live manual handoff ("Switch to Pixel" while iPhone CarPlay is active):**
   - Exact teardown sequence: host tells active sidecar (`cprxd`) to release screen/audio and pause auto-reconnect -> waits up to a bounded grace timeout (e.g. 2 s) for clean session teardown -> activates target sidecar (`aarxd`) for the chosen MAC (or wired USB device) -> restores previous state or returns cleanly to host Home if the target phone does not answer.
   - SoftAP isolation: when both phones know the same SoftAP SSID/PSK, how do we keep an idle iPhone on `wlan0` from unsolicitedly triggering CarPlay reconnection while Android Auto is active (and vice versa)?

---

## ADR-02: Shared vs. Mirrored Projection Sidecar IPC

### Context
`cprxd` exposes a small, symlink-safe Unix socket boundary (`/run/cprxd/{control,hid,gps}.sock`, `0660`) using line-delimited JSON on `control.sock`, lightweight datagrams on `hid.sock`, and `[u32_le len][H.264 Annex-B]` frames to `--vpu-sock`.

### Open Questions to Decide
1. **Common IPC schema vs. mirrored per-daemon IPC:**
   - Should `aarxd` mirror `cprxd`'s `docs/IPC_V1.md` message names and semantics (`SessionState`, `ModesChanged`, `AltAudioState`, `RadioPriority`, `SetAudioOutputReady`, `SetNightMode`, `SetPairingMode`, `ForgetDevice`, `ClearPairings`, `DumpDiag`) so host supervisors can share one projection state machine?
   - Which Android Auto concepts need new IPC messages beyond `cprxd` (for example, USB device attach/detach events, wired vs. wireless transport badge, navigation focus / cluster turn-by-turn metadata, or media-source metadata)?
2. **Video stream handoff on `--vpu-sock`:**
   - When switching between `cprxd` and `aarxd` (or preempting for a hardware Reverse camera), the host VPU sink must cleanly reject stale frames from the inactive sidecar and request a fresh H.264 SPS/PPS + IDR keyframe when foreground projection resumes.
   - Define the exact `RequestKeyFrame` / `SetVideoActive { active }` semantics on `control.sock` so `aarxd` pauses encoding (via AAP video focus loss) rather than burning Wi-Fi/CPU while hidden.

---

## ADR-03: Wired USB (AOAP) + Wireless Transport & Precedence

### Context
Unlike wired CarPlay (which requires an Apple MFi coprocessor and USB role-switching hub hardware), **wired Android Auto uses standard Linux USB Host mode plus Android Open Accessory Protocol (AOAP, `0x18D1:0x2D00` / `0x2D01`)**. That means wired Android Auto can work on standard factory USB host ports without hardware hub retrofits.

### Open Questions to Decide
1. **USB transport ownership:**
   - How does `aarxd` discover and claim AOAP-capable Android USB devices (`udev`/netlink vs. direct `rusb` / Linux `usbfs` polling) without breaking USB mass storage (FLAC/MP3 thumb drives) on sibling USB ports?
   - Should `aarxd` only switch a USB device into AOAP mode when the user has Android Auto enabled (so users who just want to charge or browse MTP/USB audio are not hijacked)?
2. **Wired vs. wireless precedence:**
   - If the driver's phone is connected wirelessly (either Android Auto or CarPlay) and someone plugs an Android phone into USB:
     * Should wired immediately take over, prompt on screen ("Switch to USB Android Auto?"), or follow a host setting?
     * If the same phone transitions from wireless to wired (plugged in to charge mid-drive), should it stay on wireless seamlessly or migrate cleanly to wired without dropping navigation?
3. **Wireless bootstrap path:**
   - Standard Android Auto Wireless uses a Bluetooth RFCOMM profile to send the head unit's SoftAP SSID, PSK, BSSID, security type, and TCP port (commonly `5277`), after which the phone joins the SoftAP and opens TLS-wrapped AAP over TCP.
   - Confirm how `aarxd` receives dynamic SoftAP credentials from the host (CLI args vs. runtime `SetWifiCredentials` IPC) so the host owns SoftAP configuration in one place.

---

## ADR-04: Audio Routing, Voice Assistant, Phone Calls, & `audio_output_ready`

### Context
Head units vary widely: full multi-channel amplifiers, split-channel navigation speakers, stereo-only benches without an external amplifier/tuner attached, and pre-wake dark boots before cabin audio hardware powers up.

### Open Questions to Decide
1. **Channel mapping & mixing:**
   - Android Auto defines distinct logical audio sinks (`MEDIA` stereo 48 kHz PCM/AAC, `SPEECH` / guidance mono/stereo 16 kHz or 48 kHz, `SYSTEM` chimes) plus `INPUT` microphone capture (16 kHz mono).
   - Should `aarxd` implement an internal real-time 48 kHz mixer (mirroring `cprxd`'s direct ALSA PCM + ducking + optional `--bose-split` L/R separation) so guidance prompts duck media cleanly and emit `AltAudioState` events for host mixer coordination?
2. **External audio sink readiness (`SetAudioOutputReady`):**
   - When the host reports `audio_output_ready = false` (no external amplifier/tuner connected on a bench, or stealth pre-wake before ACC-ON), `aarxd` must withhold Android Auto media audio focus so music continues playing out of the phone's own speaker rather than being silently consumed by the head unit.
   - Define the exact AAP `AudioFocusNotification` (`AUDIO_FOCUS_STATE_LOSS` / `AUDIO_FOCUS_STATE_LOSS_TRANSIENT` vs. `AUDIO_FOCUS_STATE_GAIN`) transitions for `audio_output_ready` `false -> true -> false` mid-session without dropping video.
3. **Phone calls (HFP vs. AAP):**
   - Android Auto typically relies on standard Bluetooth HFP for telephony audio while displaying the call UI inside projection.
   - Decide clearly whether the host (BlueZ / HFP daemon) owns HFP SCO completely while `aarxd` simply tracks call/audio focus state, avoiding duplicate SCO audio paths.

---

## ADR-05: Input Model (Rotary Commander, Multi-Touch, & Steering Wheel)

### Context
Many target head units have both a capacitive/resistive touchscreen (often locked out above low speed by OEM UX rules) and a physical rotary Commander knob (scroll, 4-way tilt, press, Back, Home, Nav, Music) plus steering-wheel buttons (Next/Prev, Voice, Answer/Hangup).

### Design Direction & Open Questions
- Android Auto's AAP `InputChannel` natively supports both `TouchScreen` events and hardware `KeyCode` / `RelativeInputEvent` (rotary encoder detents + `KEYCODE_DPAD_*` + `KEYCODE_ENTER` + `KEYCODE_BACK` + `KEYCODE_SEARCH` / voice + media keys).
- Open question: define the exact mapping on `hid.sock` (reusing `cprxd`'s lightweight ASCII/binary datagram vocabulary where possible) so the host does not need radically different input pipelines for CarPlay and Android Auto, including velocity/detent coalescing for fast rotary spins.

---

## ADR-06: Clean-Room Crypto, Dependencies, & Simulator (`--sim`)

### Constraints
- **Pure Rust, GPL-3.0-or-later:** Use pure-Rust TLS (e.g. `rustls` with verified clean-room AAP cert/session handling) and zero-bloat protobuf encoding (`prost` or hand-coded wire encoders) with zero OpenSSL, GStreamer, FFmpeg, or desktop GUI dependencies.
- **ARMv7 embedded hygiene:** Cross-compiles cleanly to `armv7-unknown-linux-gnueabihf` (`Cortex-A9 +neon`), `glibc <= 2.34`, zero `libatomic` (no 64-bit atomics), bounded memory allocation, and bounded in-memory flight recorder (`SIGUSR1`).
- **Headless simulator (`--sim`):** Must run on macOS ARM64 and Linux x86_64 with `--sim-auto-attach` and `--sim-script` so host UIs can test connect, disconnect, audio focus, night mode, rotary input, and multi-device handoff deterministically in CI.

---

## ADR-07: Event-Driven State Machines & Immutable Identity (No Heuristic Timers)

### Decision (Non-Negotiable)
Lessons learned from live multi-phone bench testing in `cprxd` apply directly to `aarxd` from day one:
- **Ban wall-clock debounce and correlation heuristics in connection/handshake/identity code:** Do not use arbitrary millisecond debounce windows or "last seen within N seconds" mutable globals to suppress duplicate packets, infer which phone connected, or mask teardown races. Drive transitions from actual protocol and lifecycle events (link/transport ACKs, authenticated peer identity, teardown completion, immediate poll wakeup). Wall-clock `CLOCK_MONOTONIC` timers are reserved strictly for hard upper-bound safety watchdogs.
- **Immutable per-session identity & 1:1 store bijection:** Represent authenticated sessions with an immutable `AuthenticatedPeer` carrying a monotonic `session_id`, and enforce provenance-typed 1:1 identity bindings in persistent pairing storage so one phone can never overwrite or impersonate another.
- **Zero silent protocol drops:** Every suppressed or out-of-state protocol message must emit a structured diagnostic log with the causal reason.
