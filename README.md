# wang-replay

English | [简体中文](README-CN.md)

Deterministic input-frame replay log.

## APIs

- `New`/`Record` frame tick, input mask and axis values
- `Serialize`/`Parse` stable `R1|seed|...` text format
- `Checksum`/`Verify` SHA-256 integrity, `Truncate`/`InputAt` helpers

## Test

```bash
CWANG=0 wang test tests/Replay.test.wang --strict -j1
CWANG=0 wang test tests/Replay.test.wang --strict --native -j1
```

Use owning `r.Record(tick, mask, x, y) -> bool` and `r.Truncate(tick)`; Record rejects invalid/nonincreasing ticks without mutation. Parse accepts exactly canonical R1 three-part text and checked signed Int64 values; malformed/overflow/duplicate/out-of-order ticks return Ok=false, never a partial result. InputAt returns an independent Frame. The in-memory format is not a streaming storage API.
