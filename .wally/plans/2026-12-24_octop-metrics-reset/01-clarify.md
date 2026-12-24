# 01 Clarify

- **目标**：在 `src/octop/infra/metrics.py` 的 `Metrics` 类中新增线程安全的 `reset(self) -> None` 方法，将全部 5 个计数器归零。
- **改动范围**：仅修改 `src/octop/infra/metrics.py` 与 `tests/unit/test_metrics.py`。
- **验收标准**：`pytest tests/unit/test_metrics.py` 全部通过，现有 `inc/set/snapshot` 行为无回归。
