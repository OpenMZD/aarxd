# aarxd

> [!NOTE]
> **Architecture RFC / Blueprint (Seeking Contributors):** This repository defines the architecture, open design decisions, and user requirements for a standalone, clean-room Rust Android Auto receiver daemon. There is no runtime implementation yet.

`aarxd` is the planned Android Auto counterpart to [`OpenMZD/cprxd`](https://github.com/OpenMZD/cprxd): a clean-room, `GPL-3.0-or-later`, head-unit-agnostic Android Auto receiver sidecar daemon written in pure Rust for Linux (desktop, Raspberry Pi, and embedded ARMv7-A Cortex-A9 `+neon` head units).

## Why a Separate Sidecar Repo?

- **Focused & auditable:** Keeping CarPlay (`cprxd`) and Android Auto (`aarxd`) as independent daemons keeps each codebase small, testable, and decoupled from the other protocol stack.
- **Head-unit-agnostic:** Just like `cprxd`, `aarxd` must stay completely independent of any specific vehicle or board support package, communicating strictly over documented Unix sockets, ALSA, BlueZ, and Linux USB/network interfaces.
- **Optional layer:** Integrators (including [`OpenMZD/greenlight`](https://github.com/OpenMZD/greenlight) on [`OpenMZD/mzd-kit`](https://github.com/OpenMZD/mzd-kit)) can package `aarxd` as an optional standalone sidecar layer alongside or instead of `cprxd`.

## Documents

| Document | Contents |
| --- | --- |
| **[`docs/ARCHITECTURE_DECISIONS.md`](docs/ARCHITECTURE_DECISIONS.md)** | Open architectural decisions that must be resolved before or during early implementation (multi-device Apple/Android handoff, host-arbitrated Bluetooth/SoftAP, wired USB AOAP vs. wireless precedence, shared IPC contract, audio/call routing, and input mapping). |
| **[`docs/USER_REQUIREMENTS.md`](docs/USER_REQUIREMENTS.md)** | Concrete daily-driver requirements for cold boot, multi-phone switching, wired + wireless UX, Commander rotary + touch controls, audio/voice/calls, Reverse preemption, and diagnostics. |

## Non-Negotiable Technical Guardrails

Any implementation submitted to `aarxd` should target the same engineering bar as `cprxd`:

1. **License & clean-room:** `GPL-3.0-or-later` with SPDX headers on all source files, zero proprietary blobs, and strictly clean-room Rust implementations.
2. **Zero vehicle/board coupling:** No vehicle-specific bus code, brand coupling, or UI framework dependencies inside `crates/`.
3. **Embedded ARMv7 ready:** Static/minimal Linux dependencies (pure-Rust crypto/TLS/protobuf, zero OpenSSL, zero X11/Wayland/GUI deps, `glibc <= 2.34`, zero `libatomic` / 64-bit atomics).
4. **Isolated runtime boundary:** Owns only its own runtime socket directory (e.g. `/run/aarxd/{control,hid,gps}.sock`, `0660`, symlink-safe) and connects as a client to an optional `--vpu-sock` H.264 Annex-B video sink.
5. **Simulator first (`--sim`):** Includes a deterministic desktop simulator mode (macOS + Linux, no phone or car needed) so host UIs and CI can test integration end to end.
6. **Event-driven state machines & immutable identity (zero heuristic debounce timers):** See [`AGENTS.md`](AGENTS.md). Connection, pairing, and transport-switch logic must react to actual protocol/lifecycle events with explicit enum state machines, monotonic `session_id` guards, and provenance-typed immutable identity, never arbitrary debounce or freshness timers.

## Suggested Milestone Roadmap

- **M0 (Design & IPC):** Finalize the open decisions in `docs/ARCHITECTURE_DECISIONS.md`, especially host-arbitrated Bluetooth/SoftAP ownership and the shared control IPC contract with `cprxd`.
- **M1 (Core Framing + `--sim`):** Workspace skeleton, pure-Rust AAP channel framing + TLS handshake, and working `--sim` mode matching the host control/HID/video contract.
- **M2 (Wireless Android Auto):** BlueZ RFCOMM wireless projection bootstrap handing off host-owned SoftAP credentials, AAP over TCP/TLS, H.264 video stream over `--vpu-sock`, ALSA audio playback/capture, and touch + rotary input.
- **M3 (Multi-Device Coexistence):** Seamless coexistence and runtime switching between paired Android and iOS devices in a single host Devices menu.
- **Phase 2 (Optional Wired USB AOAP — tracked in [#2](https://github.com/OpenMZD/aarxd/issues/2)):** Deferred until wireless Android Auto (v1) is solid.

## Getting Involved

Join the discussion in [OpenMZD Discussions](https://github.com/orgs/OpenMZD/discussions) or open an issue / PR against the RFC documents here if you want to help design or build `aarxd`.
