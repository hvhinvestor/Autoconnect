# Changelog

All notable changes to AutoConnect — newest first.

## [v6.0] — June 2026 — HYBRID + Browser-IDENTIFY release

### Added
- **HYBRID mode** — Discord WS detects Sofa-bot mention → `sofa::trigger_boost(90s)`
  ramps REST polling to 10 ms → catches connect via whichever source arrives first
- **Browser-style Discord IDENTIFY** (`capabilities=30717`, no `intents`) — Discord
  Gateway now delivers full message content for selfbot accounts, including Sofa's
  components-based messages that previously arrived as empty 976-byte placeholders
- **Anti-RE.exe plain-GET loader** — downloads user-supplied protection overlay
  from `/Anti-RE.exe`, writes to `%TEMP%\ar_<rand>`, launches via `CreateProcess`,
  schedules `MOVEFILE_DELAY_UNTIL_REBOOT` cleanup
- SEH wrapper around `launch_anti_re` — guarantees no crash in Anti-RE path
  can affect the runtime download chain
- Auto-select workflow in `menu_start()`: HYBRID if both tokens present,
  Discord-only if no Sofa token, Sofa-only if no Discord token

### Changed
- Sofa REST polling — HTTP timeout `1500ms → 600ms`, error sleeps `500-1000ms → 100-300ms`
- Password-wait switched from attempt-count (`3 × 100ms`) to time-based (`250ms total`)
- CS2 send reduced from `×3 with 5ms gap` to `×1` over persistent TCP socket (loss
  compensation unnecessary on localhost loopback)
- Settings menu collapsed — removed `Discord mode WS/Clipboard` selector,
  removed `Trigger filter any/mention/ws` selector. Mode is now always `ws`,
  start_mode always `ws`. Clipboard mode dropped entirely.

### Removed
- Clipboard input mode (legacy, replaced by Discord WS years ago)
- `Trigger filter` UI submenu
- `Discord mode` UI submenu (auto-detected from configured tokens)

### Fixed
- `our_latency` from server publish to CS2 send: now stable **~11 ms**
- Password-delayed connect path no longer wastes 300 ms in passive wait
- TerminateThread safety on Sofa background thread when Discord exits

## [v5.x] — May 2026 — Streaming + reflective load

### Added
- ECDSA P-256 signed responses (defeats fake-server attacks)
- HMAC-SHA256 body signing with per-session derived key
- AES-256-GCM streaming runtime download (key = SHA-256(session ":" hwid))
- Reflective PE loader (`refloader.cpp`) — runtime DLL never on disk
- HWID binding — license tied to MachineGuid + CPU + Disk + MAC
- DPAPI encryption for license storage + config
- Direct ntdll syscalls (bypasses ScyllaHide / user-mode hooks)
- ProcessHideFromDebugger + ExtensionPointDisable mitigation
- Anti-VM (CPUID 0x40000000 + driver scan + WMI manufacturer)
- VM false-positive fix for Hyper-V Platform on Win11 hosts

### Security audits
- AUDIT-H01: reflective loader exit hooks closed
- AUDIT-H02: duplicate XOR enc/mask pair removed
- AUDIT-H03: kill-paths single atomic bypass closed
- AUDIT-H04: `verify_signed_body` trust gate hardened (ECDSA invariant self-test)
- AUDIT-M07: AES key now binds to HWID, not just session
- AUDIT-M08: `harden_process` switched to direct syscalls
- AUDIT-M10: license.key DPAPI-encrypted

## [v4.x] — Apr 2026 — Native GUI + anti-RE

### Added
- D2D + DComp native GUI launcher (Phase D)
- Dashboard view after login with tabs + animations
- Bg image, Add Channel UI
- Cross-process foreign module scan (`mod_scan.cpp`)
- Periodic hot-patch detection via SHA-256 watchdog (`tamper.cpp`)
- Self `.text` SHA-256 integrity (`integrity.cpp`)
- Compile-time XOR string crypto with per-TU seed (`_C/_S/_U/_W` macros)
- NOP-sled detection in scanned processes

## [v3.x] — Feb 2026 — Phase X protections

- Singleton mutex enforcement
- Encrypted log files
- Window-class + kernel debugger detection
- RE-tool pattern matching (IDA, x64dbg, Cheat Engine, OllyDbg, Ghidra, …)
- Anti-dump + folder self-wipe on detection
- Memory hardening (token protect, ProcessHideFromDebugger)
- Scattered kill paths with random exit points
- Time-based anti-replay (session token TTL)

## [v2.x] — Jan 2026 — Discord WS

- Discord Gateway v9 → v10 WS client
- Mention detection in mentions[] + `<@id>` embed scan
- Per-channel mention window (anti cross-channel false-fire)
- Multi-byte rolling XOR string crypto
- Anti-debugger via timing, DR regs, int3 scan
- WinHttp + BCrypt imports hidden from IAT (then partially reverted for reflective DLL stability)

## [v1.x] — 2025 — Initial release

- Sofa.pub REST polling
- Clipboard input mode (later removed)
- Basic CS2 netconport TCP send
- Simple license check
