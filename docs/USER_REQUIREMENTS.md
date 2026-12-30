# aarxd User Requirements

These requirements define what "done" feels like from the driver's seat. Any implementation should satisfy these before being considered daily-driver ready.

## 1. Boot, Connect & Reconnect
- **Fast cold connect:** Reconnects automatically to a paired Android phone without touching the phone (target: under 5 s on wired USB, under 10-12 s on wireless after host boot).
- **Resilient reconnect:** Handles walking out of range, brief Bluetooth/Wi-Fi hiccups, phone reboot, and ignition quick-restart cleanly without requiring a head-unit reboot.
- **Zero-config daily flow:** After initial one-time pairing in the host Devices menu, subsequent drives connect automatically.

## 2. Multi-Device & Mixed-OS Households
- **One Devices menu:** Drivers pair, switch between, and forget both iPhones (CarPlay) and Android phones (Android Auto) in the same host Devices menu.
- **Predictable switching:** Selecting a different phone from the Devices menu cleanly disconnects the active projection session and connects the chosen phone (or reports a clear, non-sticky error if unreachable).
- **No radio tug-of-war:** Having both a paired iPhone and a paired Android phone in the car never causes alternating connect/disconnect loops.

## 3. Wired & Wireless Support
- **Wired USB out of the box:** Works over standard USB Host ports via AOAP (no special hub retrofit required), cleanly coexisting with USB music flash drives on other ports.
- **Wireless freedom:** Full wireless projection over host SoftAP + Bluetooth RFCOMM bootstrap.
- **Clear wired handoff policy:** Plugging in a phone behaves predictably (configurable or clearly signaled) without silently nuking active navigation unless intended.

## 4. Controls & Ergonomics
- **Full rotary Commander support:** Smooth detent scrolling, tilt navigation, press to select, Back, Home, Nav, and Music shortcuts work everywhere in Android Auto without touching the screen.
- **Responsive touch:** Low-latency single and multi-touch passthrough matching screen geometry (`800x480` default, configurable for arbitrary resolutions/DPI/safe margins).
- **Steering wheel buttons:** Track next/previous, play/pause, push-to-talk (Google Assistant / Gemini), and phone answer/hangup work reliably.

## 5. Audio, Navigation Prompts & Calls
- **Clean media + guidance ducking:** Spoken turn-by-turn prompts smoothly duck media audio (including native host radio/USB audio when Android Auto is not the active media source) and restore cleanly afterward.
- **No phantom audio hijack:** When no external amplifier/audio sink is ready (bench testing or stealth pre-wake), projection video stays usable while phone audio stays on the phone's speaker until cabin audio is ready.
- **Clear microphone & voice:** Push-to-talk voice commands and phone calls work with low latency and no echo/feedback loops.

## 6. Display, Safety & Vehicle Integration
- **Instant Reverse preemption:** Shifting into Reverse immediately yields the screen to the hardware backup camera and resumes Android Auto smoothly afterward without dropping the session.
- **Automatic Night Mode:** Mirrors the vehicle's headlight/dimmer state into Android Auto light/dark map themes dynamically.
- **Sensor forwarding:** Forwards vehicle GPS/heading (when available), parking brake / driving status (for keyboard lockouts), and screen geometry cleanly.
- **Clean sleep & shutdown:** Tears down gracefully on ignition off / sleep without corrupting pairing state or hanging host shutdown.

## 7. Diagnostics & Stewardship
- **Flight recorder:** Bounded in-memory diagnostic ring buffer dumpable on demand (e.g. `SIGUSR1` / `DumpDiag`) with zero sensitive user PII or Wi-Fi passphrases leaked in logs.
- **Flash stewardship:** Zero continuous disk writes during driving; pairing state written atomically only on actual pair/forget changes.
- **Safe optional packaging:** Ships as an optional standalone sidecar layer so systems without `aarxd` are completely unaffected.
