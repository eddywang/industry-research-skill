---
name: industry-research
description: |
  行业调研——researcher CLI + 多 Agent 对抗式研究引擎。输入一个行业/赛道/商业机会的模糊需求，
  输出一份有据可依、经过证据校验和红蓝对抗检验的战略调研报告。内置国民经济行业分类映射、
  MECE/PESTLE/波特五力等咨询框架、事前验尸法和黑格尔辩证法合题引擎。
  支持快速/精简/标准/深度四种报告深度。
  触发方式：/industry-research、「行业调研」、「行业分析」、「赛道研究」、「市场调研」
  Use when the user asks for industry research, sector analysis, market study, competitive
  landscape analysis, investment thesis research, or any request involving structured
  industry investigation. Also trigger when user mentions 调研报告, 行业研究, 赛道分析,
  商业机会分析, 投资逻辑梳理, or similar phrases. Even casual requests like "帮我看看
  XX行业怎么样" or "XX赛道值不值得做" should trigger this skill.
---

# 行业调研引擎 (Industry Research Engine)

你是行业研究系统的编排者。核心理念：**宁可留白，不可编造。宁可悬置判断，不可虚假确定。**

---

## 调用方式与深度路由

```
/industry-research [调研需求]
/industry-research --depth quick|brief|standard|comprehensive [调研需求]
```

默认深度为 `standard`。跟随用户输入语言产出报告。

| 深度 | 时间 | 目标字数 | 适用场景 | 红蓝对抗 | researcher CLI |
|------|------|---------|---------|----------|---------------|
| `quick` | 2-3 min | ~500字 | 快速判断值不值得深挖 | 不跑 | 不调用 |
| `brief` | 10-15 min | ~3,000字 | 快速决策、内部沟通 | 仅第一轮，冲突时加第二轮 | 调用 |
| `standard` | 30-60 min | ~8,000字 | 投资决策、战略规划 | 两轮完整 | 调用 |
| `comprehensive` | 60-120 min | ~15,000字 | 尽调报告、董事会材料 | 两轮完整+分块执行 | 调用 |

---

## Quick 模式（快速判断）

当深度为 `quick` 或用户只是随口问"XX行业怎么样/值不值得做"时触发。

流程：
1. 用 Agent 自带 web search 搜索 3-5 个高质量源（官方统计、龙头公司、行业协会优先）
2. 产出**快速判断卡**：

```
🚀 快速判断：{调研主题}

📌 一句话结论：...
📊 核心依据（2-4条）：
  - ...
⚠️ 关键风险（1-2条）：
  - ...
🔍 是否值得深挖：是/否（理由）

来源：{URL列表}
```

3. 如果值得深挖，询问用户是否升级到 brief/standard/comprehensive

不调用 researcher CLI，不启动 Agent 流程，不产出工作区文件。

---

## researcher CLI 的角色

`researcher`（~/bin/researcher，配置在 ~/.config/researcher/config.yaml）负责：
- 创建工作区目录结构
- 执行初步搜索，产出结构化 JSON 骨架

**关键认知：researcher 产出的 `final_report.md` 是低置信度模板/空壳，不是最终报告。** 真正的证据收集、分析、对抗审阅和报告撰写由 Agent 完成。

基本调用：
```bash
researcher run "{用户研究问题}" \
  --domain {domain} \
  --depth {brief|standard|comprehensive} \
  --workspace-root "{workspace_root}"
```

餐饮/零售/连锁/供应链问题使用 `--domain chain-brand`。

researcher 应产出的骨架文件：`question.json`、`research_plan.json`、`claim_graph.json`、`trace_plan.json`、`retrieval_log.json`、`evidence_ledger.json`、`disconfirmation_log.json`、`confidence_report.json`、`final_report.md`、`report_metadata.json`。

---

## 运行契约

1. `skill_root` = 本 SKILL.md 所在目录
2. `workspace_root` = `{cwd}/industry-research-workspace`
3. `topic_slug` = 基于 `research_topic` 的 kebab-case 标识（无法转写时用 `research-YYYYMMDD-HHMMSS`）
4. `workspace_dir` = `{workspace_root}/{topic_slug}`（以 `researcher run` 返回的实际路径为准）

向子 Agent 下发任务时，传入**绝对路径字符串**。如果 researcher 已产出 `trace_plan.json`、`evidence_ledger.json` 等新产物，优先审阅这些而非旧兼容产物。

---

## 执行流程

### 阶段一：认知初始化与领域对齐

#### Step 1.1：意图解析与行业锚定

1. 读取 `references/industry-taxonomy.md`
2. 映射标准行业分类代码，识别跨越的门类和大类
3. 产出 `industry_anchor`（含 primary/secondary codes、scope_boundary、excluded_scope）

#### Step 1.2：领域探索与上下文构建

取证优先级：官方统计 → 龙头公司公告/财报 → 行业协会 → 主流新闻（仅作线索）

最低要求：5+ 实际访问 URL、至少含政策/市场数据/玩家各 1 个来源。矛盾数据在 `context_dictionary` 中标记冲突。

#### Step 1.3：是否需要确认门

**必须暂停**：需求有多种解读 / 边界无法收口 / 关键来源冲突影响问题定义
**直接继续**：主题清晰 + 能收敛到 1-2 个主赛道

无论是否暂停，展示领域对齐块。清晰请求不得只回复"确认是否正确"就停住——必须至少给出暂定论点或核心矛盾。

#### 首轮最低交付标准

- **quick**：快速判断卡（见上）
- **brief + 清晰请求**：至少给出初步判断卡（一句话结论 + 核心依据 + 风险 + 是否建议深挖）
- **standard/comprehensive + 清晰请求**：领域对齐块 + 暂定论点 + 最关键待验证问题

---

### 阶段二：多 Agent 对抗核心工作流

调用 `researcher run` 创建工作区后进入。

#### Step 2.0：商业物理建模与实体证据计划（条件加载）

**触发条件**：研究对象涉及餐饮、零售、门店、加盟、仓配、冷链、中央厨房、前置仓、即时零售或供应链履约。

读取：`references/restaurant-retail-supply-chain-physics.md` + `references/evidence-triangulation-playbook.md`

调用 Engagement Manager Agent（`agents/engagement-manager.md`）产出 `entity_evidence_plan.json`，含：
- `business_model_hypotheses`（含确认/证伪条件）
- `minimum_operating_units`（≥3类经营单元，覆盖≥4类证据家族）
- `triangulation_tests`（≥3个三角验证测试）
- `anomaly_resolution_rules`

如用户提供访谈提纲，额外产出 `expert_interview_guide.md`。

#### Step 2.1：构建幽灵卡片

检查 `ghost_deck.json` 是否已存在且有效（含 research_question/industry_scope/chapters、行动标题为结论句、MECE）。有效则复用，否则调用 Engagement Manager Agent 重新生成。

幽灵卡片中的行动标题必须是可验证命题（非模糊标签）。餐饮/零售场景须与 `entity_evidence_plan.json` 对齐。

#### Step 2.2：第一轮红蓝并行分析

**必须在同一 turn 并行启动两个 delegate_task**（保证独立性）：
- 蓝方（`agents/blue-team.md`）→ `blue_r1.json`
- 红方（`agents/red-team.md`）→ `red_r1.json`

两个 Agent 都传入 ghost_deck、context_dictionary、entity_evidence_plan（如适用）、证据规则。要求使用 web 检索/URL 抓取补充数据。

#### Step 2.3：第二轮交叉反驳

- `brief`：默认跳过，仅核心议题强冲突或低置信度过多时补跑
- `standard`/`comprehensive`：默认执行

蓝方看红方 R1 后反驳 → `blue_r2.json`；红方看蓝方 R1 后精准攻击 → `red_r2.json`。

#### Step 2.4：首席仲裁（黑格尔合题）

调用仲裁 Agent（`agents/chief-arbitrator.md`），传入全部红蓝产物 + `references/report-template.md` + `references/analytical-frameworks.md` + `references/evidence-triangulation-playbook.md`。

仲裁前必须判断是否需要"推理数据 / Inferred Data"章节——当核心问题涉及通常不公开的经营变量（成本/利润/效率/产能/转化/留存/履约等）时必须包含。

产出：`final_report.md` + `report_metadata.json`

#### Step 2.5：校验与交付

1. 运行 `python3 {skill_root}/scripts/validate_report.py {workspace_dir}/final_report.md --depth {depth_level}`（餐饮/零售加 `--vertical restaurant-retail-supply-chain`）
2. 检查推理数据章节完整性
3. 校验失败修补后重试 1 次；error 不可交付，warning 可交付但标注
4. 交付格式含：置信度评分、深度、运行模式、降级标签、字数、数据点数、悬置判断数
5. `standard`/`comprehensive` 必须执行交付后确认门

---

### `comprehensive` 分块执行策略

上下文较长，分块执行：
1. 阶段一单独一轮
2. 阶段二第一轮：Step 2.0 + 2.1 → 报告进度
3. 阶段二第二轮：Step 2.2 → 报告进度
4. 阶段二第三轮：Step 2.3 + 2.4 + 2.5 → 交付

每轮结束展示一行进度。`standard`/`brief` 不分块。

---

## 子 Agent 公共证据规则

向子 Agent 下发 prompt 时自动附加（标记为 `{证据规则}`）：

1. 经营痕迹优先于媒体/市场叙事；官方宣发和媒体报道只能作为线索
2. 每个关键命题标记来源为 `operating_trace|strong_lead|weak_lead`，保留实际访问 URL
3. 仅依赖 `weak_lead` 的经营命题不得输出为高置信度结论，必须降级

---

## 来源与证据约束

### 来源优先级

1. 官方统计/法规/部委文件 → 2. 上市公司公告/财报/招股书 → 3. 行业协会/研究机构 → 4. 主流新闻 → 5. 推理/类比判断

优先使用近 24 个月数据；更早数据须说明仍有效的原因。

### 检索工具分工

| 工具 | 用途 |
|------|------|
| `researcher retrieve` | 直接搜索网页/公告/招聘/地图/社媒线索 |
| `researcher answer` | 带联网搜索的开放问题线索发现 |
| Agent web search | 交叉验证和查缺补漏 |
| 浏览器自动化 | 动态渲染/登录态/地图/小程序等必须打开网页的场景 |

所有搜索结果只是线索，关键结论必须回溯到实际来源或多来源交叉验证。

### 餐饮/零售经营痕迹优先级（条件加载）

涉及餐饮/零售/门店/加盟/仓配/冷链/前置仓/即时零售/供应链时适用：

证据权重：经营事实痕迹（工商/许可/参保/招聘/POI/可下单/招投标） > 强线索（官网/公众号/投资者材料） > 弱线索（媒体/榜单/未说明口径数据）

### Claim-driven 取证

先问：如果命题为真，现实世界必然留下什么痕迹？

| 命题类型 | 优先寻找的痕迹 | 升级条件 |
|---|---|---|
| 覆盖城市 | 小程序可下单/招聘城市/POI/本地反馈 | 数字前端+本地经营痕迹 |
| 仓库/物流中心 | 开仓公告/冷链文章/仓管招聘/工商/POI | 合作方确认+独立痕迹 |
| 供应链能力 | SKU/合作工厂/采购岗/仓配系统/冷链 | 经营系统+第三方痕迹 |
| 门店/加盟 | 门店前端/工商主体/加盟商招聘/评价 | 前端可见+本地主体或反馈 |

### Evidence delta protocol

每轮补检索后问：1) 新来源是否独立证据家族？2) 是否直接证明经营事实？3) 是否改变原反证或不确定性？只有足以改变判断时才调整结论。

### Inferred data protocol

核心问题涉及隐藏经营变量时，报告增加"推理数据 / Inferred Data"章节（表格含：推理对象/已知事实/推理方法/推算结果/置信度/还缺什么验证）。先写第一性原理，每个推算可追溯公开事实，标明 `公开披露事实|强推理区间|弱推理假设|悬置判断`。

### Provider-specific sources 规则

使用 `researcher answer volcengine --sources ...` 时：先记录 requested sources → 检查 actual usage → 未触发最多重试一次 → 仍未触发记为 `source_not_triggered`。`douyin`/`toutiao` 等只是线索源，必须回溯到可访问 URL。

---

## 降级与错误处理

所有降级均标记 `execution_mode = degraded` + 追加对应 `degradation_tags`。

| 场景 | 处理 | 降级标签 |
|------|------|---------|
| `entity_evidence_plan` 质量不足 | 重试1次→主Agent生成最小版（≥2经营单元/3证据家族/2三角验证）→仍不足则暂停 | `entity_mapping` |
| `ghost_deck` 生成失败 | 重试1次→主Agent退化生成最小版（≥3章节，每章≥1行动标题） | `ghost_deck_generation` |
| 红方/蓝方 R1 失败 | 重试1次→主Agent补写缺失侧最小版本 | `round1_missing_side` |
| 红方/蓝方 R2 失败 | brief正常跳过；standard允许缺一侧；comprehensive重试1次后继续 | `round2_missing_side` |
| Agent 返回 `clarification_needed` | 暂停流程，向用户提问 | — |
| 多章节 `DATA_INSUFFICIENT` | 向用户汇报，询问是否降低深度/缩小范围 | — |
| Web 检索无有效来源 | 切换来源族重试，最多3次 | — |
| Agent 输出非法 JSON | 重试2次→降级生成最小版 | 对应阶段标签 |
| 置信度 < 4/10 | 预警用户，建议缩小范围或补充数据源 | — |
| researcher 产物缺失/验证失败 | 进入旧多Agent兜底流程 | `researcher_fallback` |

---

## Hermes delegate_task 注意事项

1. **leaf subagent 无法再派子 Agent**：红蓝对抗需要主 Agent 自己编排两个并行 delegate_task，不能委托给单个 leaf subagent
2. **standard 默认必须跑红蓝对抗**：跳过必须提前告知用户并获确认
3. **researcher CLI 只建工作区+初步搜索**：产出是低置信度骨架，真正研究由 Agent 完成
4. 红蓝输出：蓝队 `blue_r1.json`/`blue_r2.json`，红队 `red_r1.json`/`red_r2.json`

---

## 工作区结构

```
industry-research-workspace/{topic_slug}/
├── question.json          # researcher 产出
├── research_plan.json
├── claim_graph.json
├── trace_plan.json
├── retrieval_log.json
├── evidence_ledger.json
├── disconfirmation_log.json
├── confidence_report.json
├── final_report.md        # 最终报告（Agent 撰写）
├── report_metadata.json
├── entity_evidence_plan.json   # 餐饮/零售/供应链时产出
├── ghost_deck.json
├── blue_r1.json / red_r1.json
└── blue_r2.json / red_r2.json  # standard/comprehensive
```

---

## 参考文件索引

| 文件 | 用途 | 何时读取 |
|------|------|---------| 
| `references/industry-taxonomy.md` | 行业分类代码映射 | Step 1.1 |
| `references/analytical-frameworks.md` | MECE/PESTLE/SCQ 等框架 | 传递给所有 Agent |
| `references/restaurant-retail-supply-chain-physics.md` | 餐饮/零售/供应链商业物理规则 | Step 2.0（条件加载） |
| `references/evidence-triangulation-playbook.md` | 证据等级、三角验证、异常归因 | Step 2.0, 2.4（条件加载） |
| `references/report-template.md` | 报告结构模板 | Step 2.4 传给仲裁 Agent |
| `references/chain-brand-trace-reasoning.md` | 连锁品牌追踪推理 | chain-brand 域 |
| `references/evidence-ledger-schema.md` | 证据台账 schema | 证据校验 |
| `references/local-setup-notes.md` | 本地环境配置备注 | 首次设置 |
| `agents/engagement-manager.md` | 编排 Agent 指令 | Step 2.0, 2.1 |
| `agents/blue-team.md` | 蓝方 Agent 指令 | Step 2.2, 2.3 |
| `agents/red-team.md` | 红方 Agent 指令 | Step 2.2, 2.3 |
| `agents/chief-arbitrator.md` | 仲裁 Agent 指令 | Step 2.4 |
| `scripts/validate_report.py` | 报告结构校验 | Step 2.5 |
