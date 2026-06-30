# 行业调研引擎 (Industry Research Engine)

一个 AI Skill，将模糊的行业/赛道/商业机会需求，转化为有据可依、经过红蓝对抗检验的战略调研报告。

## 核心特点

- **四种深度**：Quick（2分钟快判）→ Brief → Standard → Comprehensive（尽调级）
- **红蓝对抗**：蓝队做多 + 红队做空 + 仲裁合题，避免单向偏见
- **证据驱动**：经营痕迹优先于媒体叙事，Claim-driven 取证
- **多 Agent 编排**：Engagement Manager + Blue Team + Red Team + Chief Arbitrator

## 模式对比

| 深度 | 时间 | 字数 | 适用场景 | 红蓝对抗 |
|------|------|------|---------|----------|
| `quick` | 2-3 min | ~500字 | 快速判断值不值得深挖 | 不跑 |
| `brief` | 10-15 min | ~3,000字 | 快速决策、内部沟通 | 仅一轮 |
| `standard` | 30-60 min | ~8,000字 | 投资决策、战略规划 | 两轮完整 |
| `comprehensive` | 60-120 min | ~15,000字 | 尽调报告、董事会材料 | 两轮+分块 |

## 使用方式

```bash
# Hermes Agent
cp -r . ~/.hermes/skills/research/industry-research/

# 调用
/industry-research --depth quick 新能源灭火剂赛道
/industry-research 跨境电商供应链
```

## 依赖

- [researcher CLI](https://github.com/eddywang/researcher)（~/bin/researcher）
- Hermes Agent 的 delegate_task 能力（红蓝并行）

## 目录结构

```
├── SKILL.md                 # 主编排逻辑
├── agents/
│   ├── engagement-manager.md
│   ├── blue-team.md
│   ├── red-team.md
│   └── chief-arbitrator.md
├── references/
│   ├── industry-taxonomy.md
│   ├── analytical-frameworks.md
│   ├── report-template.md
│   ├── evidence-triangulation-playbook.md
│   ├── restaurant-retail-supply-chain-physics.md
│   ├── chain-brand-trace-reasoning.md
│   ├── evidence-ledger-schema.md
│   └── local-setup-notes.md
└── scripts/
    └── validate_report.py
```

## License

MIT
