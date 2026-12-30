---
name: wang-replay
description: "Record deterministic input frames and validate replay log checksum."
---

<!-- wang-library-agent-skill:v1 -->
# wang-replay

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-replay`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Historical reviewed source revision: `66b31f168d236c4ddadd8b5527715807cc8f51be` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Replay = { git = "https://github.com/neko233-com/wang-replay", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Replay;`. Do not silently update an existing lock.

## Choose the API

`New`, owning `Replay.Record` and `Replay.Truncate`, `Serialize`, `Parse`, `Checksum`, `Verify`

- Preserve seed, ticks and input masks/axes; parse and verify checksum before replay, check truncation/index limits.

## Boundaries

- Checksum is integrity check, not secure signature or complete deterministic engine simulation.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Replay.test.wang`.
- Example from repo root: `wang test tests/Replay.test.wang --strict -j 1` and `wang test tests/Replay.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Canonical migration acceptance: Mac arm64 source VM compiler SHA-256 f8303db48a093b74e3ba1adf12b2ecd46d1b04853b11157df075572e2818b3c2, strict ownership zero and 2/2 targeted tests. No cross-platform/native rerun in this stage.

Record rejects nonincreasing/negative ticks without mutation; Truncate explicitly rewinds. Parse requires exactly three R1 sections, canonical bounded signed Int64 decimal numbers and increasing nonnegative ticks, no partial output. InputAt returns a separate Frame copy. Serialization joins frame rows once; this is in-memory, not a streaming file format.
