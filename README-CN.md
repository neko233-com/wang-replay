# wang-replay

[English](README.md) | 简体中文

确定性输入帧回放记录。

## API

- `New`/`Record` 记录 tick、输入 mask 与轴向输入
- `Serialize`/`Parse` 稳定 `R1|seed|...` 文本格式
- `Checksum`/`Verify` SHA-256 校验，`Truncate`/`InputAt` 辅助函数

## 测试

```bash
CWANG=0 wang test tests/Replay.test.wang --strict -j1
CWANG=0 wang test tests/Replay.test.wang --strict --native -j1
```

使用实例方法 `r.Record(tick, mask, x, y) -> bool`、`r.Truncate(tick)`；拒绝负数、重复或逆序 tick 且不修改状态。Parse 严格校验三段 R1 与 Int64 格式及范围，失败不返回部分回放。InputAt 返回独立副本。当前格式在内存中处理，不是流式存储 API。
