# BASELINE_PROMPT — oahcom/mc-decision-knowledge

- Repository: `oahcom/mc-decision-knowledge`
- Default Branch: `main`
- Stack: JSON/YAML 知识库 (`knowledge/`, `sources/`, `schemas/`, `templates/`) + Python 3 校验与审计工具 (`scripts/`)
- Baseline Date: `2026-12-05`
- Authority Sources: `README.md`, `project.json`, `docs/ai-decision-knowledge-spec.md`, `docs/source-collection-policy.md`, `prompts/00_master_prompt.md`

## 1. 定位与边界

本仓库是面向“dsv4.1 通过协议层玩 Minecraft”的可验证玩家决策知识层，沉淀五类结构化决策知识：`strategies`、`playbooks`、`failures`、`tool_guides`、`ai_heuristics`。

- 目标版本严格限定为 Minecraft Java 版 `26.3`（2026-11-01 确认的当前正式版）；`26.4` 为开发快照，严禁作为目标版本写入版本专属结论。
- 首个里程碑为 `spawn_to_iron`（开局资源建立、石质工具、食物与安全基线、铁矿获取与熔炼、铁质关键装备）。
- 本仓库仅沉淀有证据支撑的结构化决策知识与校验脚本，不充当泛百科搬运库，也不承载游戏协议客户端代码。

## 2. 分支与发布规则

- 默认主分支为 `main`；按批次推进知识生产（每批建议 10–20 条），遵循 `prompts/00_master_prompt.md` 及分阶段提示词 `01` 至 `05` 顺序执行，不得让模型单次跨越全部阶段。
- 本仓库无 GitHub Actions CI，批次合并入 `main` 前必须在本地通过全部校验器、语义审计器与单元测试，并产出批次报告至 `reports/`。

## 3. 审查与验收红线

- 证据与置信度红线（`project.json`）：
  - 每条知识必须引用至少一个已登记的 `source_id`；具体版本写入 `game_versions`。
  - 默认 `validation_status` 为 `draft`；无法核验的社区经验保留 `draft` 与 `low` 置信度。
  - 高置信度（`high`）仅允许来自 `replay_verified` 或 `human_verified`。
  - 版本冲突不合并，保留多条并标明适用版本；废弃条目保留并标记 `deprecated`。
- 必跑本地门禁（本机环境使用 `python3`）：
  - `python3 scripts/validate_knowledge.py`
  - `python3 scripts/validate_knowledge.py --require-nonempty`
  - `python3 scripts/audit_knowledge.py`
  - `python3 -m unittest discover -s scripts -p "test_*.py"`
  - 数值溯源审计：`python3 scripts/audit_numeric_traceability.py`（如涉及数值阈值改动）。

## 4. 禁止事项

- 严禁编造无 `source_id` 证据支撑的“事实”结论，或将未经回放/人工验证的条目提升为高置信度。
- 严禁将 `26.4` 开发快照特性写入 `26.3` 目标结论，或强行合并存在版本冲突的知识条目。
- 严禁绕过登录/付费墙/验证码/速率限制、`robots.txt` 或平台条款抓取来源，严禁采集私人个人信息。
- 严禁在 `validate_knowledge.py` 或 `audit_knowledge.py` 返回非 0 时继续进入下一批次或合入 `main`。
