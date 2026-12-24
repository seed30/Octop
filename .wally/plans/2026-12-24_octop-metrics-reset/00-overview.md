# 为 Octop Metrics 类新增线程安全的 reset() 方法及单元测试

## Meta

| 项 | 值 |
|----|----|
| 分支 | `feature/octop-metrics-reset` |
| 负责人 | `admin` |
| 摘要 | 为 src/octop/infra/metrics.py 的 Metrics 类新增线程安全的 reset() 清零方法，并在 tests/unit/test_metrics.py 补充单元测试 |
| 风险等级 | 低：仅新增独立方法与单测，不影响现有接口行为 |

## Progress

- [x] 01. Clarify → [01-clarify.md](./01-clarify.md)
- [x] 02. Plan → [02-plan.md](./02-plan.md)
- [ ] 03. Implement → [03-implement.md](./03-implement.md)
- [ ] 04. Build [SKIPPED: not configured] → [04-deploy.md](./04-deploy.md)
- [ ] 05. IT [SKIPPED: not configured] → [05-it.md](./05-it.md)
- [ ] 06. Commit → [06-review-commit.md](./06-review-commit.md)
