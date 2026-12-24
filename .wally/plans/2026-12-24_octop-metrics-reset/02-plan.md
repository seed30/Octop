# 02 Plan

1. 在 `src/octop/infra/metrics.py` 的 `Metrics` 类新增线程安全的 `reset(self) -> None` 方法：
   - 在 `with self._lock:` 保护下将 `messages_total`、`stream_errors_total`、`cron_runs_total`、`cron_errors_total`、`agent_active` 均设为 `0`。
2. 在 `tests/unit/test_metrics.py` 新增 `test_metrics_reset()`：
   - 先调用 `inc()` 和 `set()` 写入非零值，确认 `snapshot()` 非零；
   - 再调用 `reset()`，断言 `snapshot()` 中 5 个字段均为 `0`。
3. 运行 `pytest tests/unit/test_metrics.py` 验证通过。
