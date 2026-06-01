# AutoConnect

Native Windows tool that auto-joins CS2 servers when a Discord bot or matchmaking
site (Sofa.pub, fastcup, freeshend, pro100) publishes a `connect IP; password XXX`
string for a match. Latency from server publish to in-game connect: **~11 ms**.

Built end-to-end in modern C++20 (no Node, no Electron, no Python). Total binary
size ~600 KB launcher + 480 KB runtime DLL. Runtime is streamed AES-256-GCM
encrypted from the licensing server and reflectively loaded — never touches disk.

> ⚠ **This is proprietary software.** Source is published as a portfolio /
> backup, not as open source. See [`LICENSE`](./LICENSE) — all rights reserved,
> no redistribution / no derivative works without written permission.

---

## Features

### Connect detection
- **Discord Gateway WS** (selfbot, browser-style `IDENTIFY` with `capabilities=30717`)
  — receives the full message content of bot messages others can't see
- **Sofa.pub REST polling** — adaptive 10–1000 ms with hot-loop boost
- **Hybrid mode** — Discord WS detects the lobby mention, signals Sofa REST to
  ramp up to 10 ms polling, catches the connect via whichever channel fires first
- **CS2 netconport** — persistent TCP socket with `TCP_NODELAY`, single-write send

### Anti-RE / anti-tamper
- Reflective PE loader (no temp file on disk, PE headers wiped after load)
- Compile-time XOR string obfuscation with per-translation-unit seed (`_C` `_S` `_U` `_W` macros)
- Direct `ntdll` syscalls (bypasses ScyllaHide / user-mode hooks)
- ECDSA P-256 signed responses (client-side public-key verification — defeats fake-server attacks)
- HMAC-SHA256 body signing (replay protection + tampering detection)
- Per-session AES-256-GCM key bound to HWID (`SHA-256(session ":" hwid)`)
- Periodic SHA-256 hot-patch detection for guarded functions
- RE-tool scanner (IDA, x64dbg, Cheat Engine, OllyDbg, Ghidra, Binary Ninja, …)
- VM detection (CPUID `0x40000000` hypervisor leaf + driver scan + WMI manufacturer)
- DPAPI-encrypted license storage, HWID-bound to MachineGuid + CPU + Disk + MAC
- ProcessHideFromDebugger + `ExtensionPointDisable` mitigation policy
- HTTPS cert pinning infrastructure (activated when server moves to HTTPS)
- Singleton mutex — only one process per machine
- Anti-VM, anti-dump (`SecureZeroMemory` on secrets, encrypted-at-rest token storage)

### License / streaming
- KeyManager backend mints time-limited HWID-bound license keys
- Launcher POSTs to `/api/client/runtime` with `{code, hwid, session}`
- Server returns ECDSA-signed `{nonce, ciphertext, tag}` envelope
- Client verifies signature → derives per-session AES key → decrypts runtime → reflective load
- Optional secondary `/Anti-RE.exe` endpoint for additional user-supplied protection layer
- Server-side ban-list with periodic watchdog from launcher
- Heartbeat enforcement (server can revoke session mid-run)

---

## Architecture

```
                  Sofa.pub                Discord Gateway
                  REST API                wss://gateway.discord.gg
                      │                            │
                      │ HTTPS                      │ WSS (browser IDENTIFY)
                      │                            │
        ┌─────────────┴───────────┐    ┌───────────┴───────────┐
        │ sofa::run (REST poller) │    │ discord::run_ws       │
        │  adaptive 10-1000ms     │    │  selfbot, hybrid trig │
        └─────────────┬───────────┘    └───────────┬───────────┘
                      │                            │
                      └────────────┬───────────────┘
                                   ▼
                       connect_parse::parse
                       (regex-free FSM, 3 formats)
                                   │
                                   ▼
                        cs2::Connection::send
                       (persistent TCP, NODELAY)
                                   │
                                   ▼
                     CS2 -netconport 21212 -insecure
                       "connect IP; password XXX\n"
```

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for full deep-dive.

---

## Repo layout

```
.
├── README.md           ← this file
├── LICENSE             ← proprietary, all rights reserved
├── CHANGELOG.md        ← versioned change log
├── .gitignore
│
├── src/                ← shared C++ modules (54 files)
│   ├── discord.cpp/hpp     Discord WS Gateway client
│   ├── sofa.cpp/hpp        Sofa.pub REST poller
│   ├── connect_parse.cpp   parser
│   ├── cs2.cpp/hpp         CS2 netconport TCP wrapper
│   ├── clip.cpp/hpp        clipboard mode (legacy)
│   ├── http.cpp/hpp        WinHTTP wrapper + WebSocket
│   ├── stream.cpp/hpp      runtime AES streaming + reflective load
│   ├── license.cpp/hpp     HWID bind + DPAPI + KeyManager voucher
│   ├── refloader.cpp/hpp   reflective PE loader
│   ├── crypto_util.cpp/hpp BCrypt wrappers (SHA-256, HMAC, AES-GCM, ECDSA)
│   ├── crypto_strings.hpp  compile-time XOR macros
│   ├── secure_string.cpp/hpp wipe-on-destroy secret storage
│   ├── api_resolver.cpp/hpp runtime-resolved WinAPI imports (IAT hide)
│   ├── syscalls.cpp/hpp    direct ntdll syscalls
│   ├── antidump.cpp/hpp    PE-header wipe
│   ├── anti_patch.cpp/hpp  guarded function integrity
│   ├── mod_scan.cpp/hpp    cross-process foreign module scan
│   ├── protect.cpp/hpp     RE-tool detection
│   ├── tamper.cpp/hpp      periodic hot-patch watchdog
│   ├── integrity.cpp/hpp   self .text SHA-256
│   ├── cert_pin.cpp/hpp    HTTPS cert pinning
│   ├── hwid.cpp/hpp        machine fingerprint
│   ├── security.cpp/hpp    high-level coordinator
│   ├── config.cpp/hpp      DPAPI-encrypted config.ini
│   ├── json.cpp/hpp        minimal JSON parser
│   ├── util.cpp/hpp        string / time helpers
│   ├── console.cpp/hpp     ANSI-coloured TUI
│   └── tamper.cpp/hpp, ac_voucher.hpp ...
│
├── launcher/           ← entry points
│   ├── main_streaming.cpp  (production)
│   ├── main.cpp            (standalone, no streaming — for dev)
│   ├── build_streaming.cmd
│   ├── build_streaming_prod.cmd
│   ├── build.cmd
│   └── build_protect.cmd
│
├── runtime/            ← reflectively-loaded DLL
│   ├── runtime_main.cpp
│   └── build.cmd
│
├── server/             ← Node.js / Express backend stubs
│   ├── DEPLOY.md
│   ├── hmac_verify.js
│   ├── integrity_check.js
│   └── test_middleware.sh
│
└── docs/               ← deep-dive markdown
    ├── ARCHITECTURE.md
    ├── BACKEND_*.md      handlers spec
    ├── DEPLOY_ECDSA.md   signing key generation
    ├── SECURITY_AUDIT_*.md
    └── VMPROTECT_INTEGRATION.md
```

---

## Build

Requires:
- Windows 10/11 x64
- MSVC `cl.exe` 19.34+ (C++20 / `/std:c++20`)
- Windows SDK 10.0.22621+

```cmd
:: Runtime DLL (485 KB)
cd runtime
build.cmd

:: Launcher (594 KB)
cd ..\launcher
build_streaming.cmd
```

Output:
- `runtime\runtime.exe` — encrypted at server side, streamed to launcher
- `launcher\AutoConnect-protected-streaming.exe` — distributed to end users

See [`docs/BUILD.md`](./docs/BUILD.md) for full build matrix (debug / release / VMProtect-wrapped).

---

## Deploy

```
[ Server side ]
1. Put runtime.exe in /opt/hvhq-license/runtime/runtime.exe
2. Node.js Express server.js loads it, encrypts per-session AES-256-GCM,
   ECDSA-signs the envelope, returns to client.
3. Generate ECDSA P-256 keypair (see docs/DEPLOY_ECDSA.md)
4. Embed public key (XOR-obfuscated) in src/license.cpp

[ Client side ]
1. User downloads AutoConnect-protected-streaming.exe
2. Activates license key → server validates, returns session token
3. POST /api/client/runtime → server returns AES-encrypted runtime
4. Client decrypts, reflectively loads — runtime never on disk
5. Optional: POST /api/client/anti-re → user-supplied protection overlay
```

Full deploy guide: [`server/DEPLOY.md`](./server/DEPLOY.md)

---

## Performance

Real measurements on RU IP (RTT ~80–150 ms to sofa.pub, ~50–80 ms to gateway.discord.gg):

| Path | Latency | Notes |
|------|---------|-------|
| Sofa REST → CS2 send | **11 ms** | our_latency, post server_connect publish |
| Discord WS → CS2 send | **20–30 ms** | post message arrival |
| Manual copy-paste | 500–3000 ms | what we replace |

Adaptive polling:
- Hot loop (`preparing` / `boost`): 10–25 ms
- Match queued: 75 ms
- Idle: 1000 ms

---

## Security model

The streaming architecture means runtime code lives only in RAM on the user's
machine, decrypted with a key derived from `(session_token, hwid)`. Even with
a full process dump, the cracker gets the decrypted PE but the per-session key
is one-time and tied to that specific HWID — replaying the dump on another
machine fails.

Cracker effort to defeat the protection:
- Bypass ECDSA verify (need server's private key) — **impossible** without server compromise
- Replay AES-encrypted runtime (need HWID match) — **impossible** across machines
- Hook in-memory after load — **detected** by `tamper.cpp` SHA-256 watchdog
- Patch the watchdog — guarded functions also include the watchdog itself
- Run in VM/sandbox — detected by CPUID + driver scan
- Attach debugger — `ProcessHideFromDebugger` + RE-tool process scan + window scan

Full threat model: [`docs/SECURITY_AUDIT_FRESH.md`](./docs/SECURITY_AUDIT_FRESH.md)
+ [`docs/SECURITY_AUDIT_ROUND2.md`](./docs/SECURITY_AUDIT_ROUND2.md)

---

## License

**All rights reserved.** Source published for portfolio / backup purposes only.
You may **not**:

- Redistribute the source or binaries
- Create derivative works
- Use commercially without written permission
- Cracking / circumventing the license check is a violation of the
  [Computer Misuse Act 1990 (UK)](https://www.legislation.gov.uk/ukpga/1990/18/contents)
  and equivalent laws in other jurisdictions

See [`LICENSE`](./LICENSE) for full terms.

---

## Disclaimer

This project automates UI interactions with Discord (selfbot — violates
[Discord ToS](https://discord.com/terms)) and matchmaking services
(may violate respective terms of service / league rules). Use entirely at your
own risk; the author is not liable for account bans, suspensions, or losses.
Intended for the original developer's own use against own accounts; published
here as portfolio.

The anti-RE / obfuscation / reflective-load techniques used here are dual-use:
applied defensively here, applied offensively in malware. **Do not use any
code from this repository for malicious purposes.**
