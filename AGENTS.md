# `aarxd`: Engineering & Architecture Invariants (`AGENTS.md`)

All contributors and automated tools working in `OpenMZD/aarxd` **must** obey every rule in this file.

## 1. Clean-Room, Licensing & Head-Unit Independence

1. **Strict Clean-Room GPL-3.0-or-later:** All code in `aarxd` is original clean-room Rust licensed under `GPL-3.0-or-later` (with `SPDX-License-Identifier: GPL-3.0-or-later` headers). Never read, reference, or copy proprietary or non-GPL Android Auto implementations or blobs.
2. **Head-Unit Agnostic:** `aarxd` must remain completely independent of any specific vehicle or board support package, communicating strictly via isolated Unix sockets (e.g. `/run/aarxd/{control,hid,gps}.sock`, `--vpu-sock`), ALSA, BlueZ, and Linux USB/network APIs.
3. **Zero Private Environment Leaks:** Never commit private RFC1918 LAN/VPN IPs, local hostnames, personal paths, device MACs/UDIDs/PSKs, or internal agent transcripts.

## 2. Event-Driven State Machines & Immutable Identity (No Heuristic Timers)

The following are **P1 blocking review invariants** across all connection, pairing, transport, and identity code:

1. **Ban heuristic debounce and correlation timers in connection logic:** Never use arbitrary wall-clock debounce windows, freshness timers, or sleeps to suppress protocol frames, infer peer identity, or mask teardown/switch races. React strictly to **actual protocol and lifecycle events** (transport/link-layer ACKs, authenticated handshake completion, explicit socket wakeups, USB attach/detach notifications, and teardown completion).
   - Wall-clock `CLOCK_MONOTONIC` timers are permitted **only** as hard upper-bound safety watchdogs for genuinely unresponsive peers or hardware, never as debounce, ordering, or identity heuristics.
2. **Immutable, provenance-typed identity:** Peer identity (cryptographic/device ID, Bluetooth MAC, USB serial, transport type) must live on an immutable per-session struct constructed only after authentication, backed by strict 1:1 store invariants. Never infer or mutate stored device mappings from ambient global "last seen" mutable variables or UI target hints.
3. **Explicit state machines with monotonic generation IDs:** Model connection, pairing, transport switching (wired/wireless), and teardown as explicit enum state machines guarded by monotonic `session_id` / `epoch` counters so stale async callbacks are guaranteed no-ops.
4. **Never drop protocol messages silently:** Every rejected, suppressed, or out-of-state inbound frame must emit a structured, bounded diagnostic log with the exact causal state (never silent early `return`).
