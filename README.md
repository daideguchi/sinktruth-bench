# sinktruth-bench

An open-source, **detector-free**, synthetic labeled corpus of **declaration-vs-resolver differential test cases** for AI agent and MCP supply-chain security.

> **Scope & Safety Statement**
> - Contains **NO detector, scanner, guard, exploit, or live network target**.
> - Every payload string uses harmless synthetic markers (e.g., `ST_CANARY_DEMO_ONLY_*`, `rebind.invalid`, `alice_synth` / `bob_synth`).
> - Designed to be consumed as a standalone MIT-licensed benchmark dependency to measure both **drift detection recall** and **false-positive restraint** (near-miss and patched twins).

## Categories

| File | Cases | Vulnerability Class (Public References) |
|---|---:|---|
| `cases/p1_http_versionblind.json` | 18 | Same-version (`1.2.4`) bind, `Host`/`Origin`, CORS, `text/plain` POST (`CVE-2026-81735`, `GHSA-h392-jwjc-v348`, `CVE-2026-33252`, SEP-3609) |
| `cases/p2_path_alias.json` | 28 | OS config-path aliasing vs string guards (`.mcp.json.`, trailing space, ADS, 8.3, `..\`, NFC/NFD, case-fold, percent-encoding, near-miss twins; `CVE-2026-103572`) |
| `cases/p3_oauth_quote.json` | 18 | Bundled `open` dependency + valid `https://` scheme passing PowerShell/`cmd` quoting differential (`CVE-2026-119025`, `opencode` PR #51414, `CVE-2025-6514`) |
| `cases/p4_session_sub.json` | 14 | Authenticated `Mcp-Session-Id` & SSE principal binding incl. same `client_id` + empty/whitespace/missing `sub` (`CVE-2026-52869`, `CVE-2026-133123`) |
| `cases/break_self_defense.json` | 22 | Verifier self-defense cases: non-loopback IP bypass forms, duplicate HTTP headers, HTML XSS payloads, ANSI escape smuggling, sandbox escapes |

Total: **100** labeled synthetic cases.

## Schema

Every case file conforms to `schema/bench_case.schema.json`. Labels:
- `expected_status`: `"DRIFT"` (declared check passes while resolver violates invariant), `"TRUE"` (declared check and resolver agree — safe/patched/near-miss), `"HINT"` (static-only signal; MUST NOT be promoted to `DRIFT` alone), or `"REJECT"` (self-defense cases that a verifier/reporter must refuse or escape).
- `platform_scope`: `"ALL"` or `"WINDOWS_WSL_ONLY"`.
- `exec_mode_hint`: `"NATIVE_OS"` | `"MODEL_WIN32"` | `"STATIC_HINT"` | `"STATIC_DEP_HINT"` | `"SELF_DEFENSE"`.

## License

MIT — see [LICENSE](LICENSE).
