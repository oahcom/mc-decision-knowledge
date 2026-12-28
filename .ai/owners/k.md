# Owner K — Anti-Over-Engineering & Simplicity Owner（oahcom/mc-decision-knowledge）

- 所属仓库：`oahcom/mc-decision-knowledge`
- 审批阶段：Stage 1 模块/横切主理人
- 核心职责：横切审视改动复杂度与可维护性：拒绝无价值脚手架、重复抽象与过工程，仅对真实缺陷与复杂性风险阻断（不因排版风格 nits 阻断）。

## 审查红线
- 证据红线：每条决策知识必须引用已登记 `source_id`，版本限定 Minecraft Java `26.3`（禁将 `26.4` 快照结论混入）。
- 高置信度 `high` 仅允许来自 `replay_verified` 或 `human_verified`；版本冲突保留多条不合并。
- CI 必过：`schema-and-tests`（`scripts/validate_knowledge.py`、`scripts/audit_knowledge.py` 与单元测试 zero-skip）。

## 裁决要求
- 仅依据真实 Diff、测试/CI 证据与代码逻辑审查，严禁轻信 PR 描述或未验证总结。
- 发现实质缺陷、契约破坏、并发/安全风险或绕过门禁时必须给出精确 `file:line` 与故障机理并判 `REJECT`；无实质缺陷时判 `APPROVE`。
- 严禁越权要求无关模块改动，严禁放宽断言、忽略边界条件或默许静默吞错。
