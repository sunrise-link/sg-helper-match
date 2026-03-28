# PRD：Helper Matching Agent Skill

**版本**：v0.2
**日期**：2026-03-25
**状态**：需求确认中

---

## 1. 产品概述

### 1.1 定位

一个免费的 AI Agent Skill，让雇主可以通过自己的 AI agent 直接查询 Sunrise Link 的女佣候选人数据库，完成初筛，然后引导雇主前往 [sunriselink.sg](https://www.sunriselink.sg) 办理后续中介服务。

Skill 本身不产生收入，其价值在于为 Sunrise Link 女佣中介在 AI agent 生态中建立早期占位，降低获客成本。

### 1.2 目标用户

**主要用户**：新加坡及目标市场中，习惯使用 AI agent 处理日常事务的雇主。

典型画像：
- 居住在新加坡，有雇用家庭女佣的需求
- 日常使用 Claude、Cursor、GitHub Copilot 等支持 agent skill 的工具
- 希望通过 AI agent 完成候选人初筛，节省自己在多个平台逐一浏览的时间

**间接用户**：雇主委托其 AI agent 代为执行查询任务（agent 作为操作者，雇主作为决策者）。

### 1.3 核心原则

- **隐私优先**：不对外暴露候选人的姓名、照片、联系方式等个人身份信息
- **引流而非替代**：Skill 完成初筛，最终成交在 Sunrise Link 网站完成
- **只展示可用候选人**：仅返回状态为 `available` 的候选人

---

## 2. 用户场景

### 场景 A：结构化搜索（雇主需求明确）

**背景**：雇主已清楚知道自己的需求，直接在 agent 中描述。

**典型对话**：

> **雇主**：Find me a Filipino helper with infant care experience, budget SGD 600–700/month, must speak English.
>
> **Agent（使用 skill）**：I found 3 candidates matching your requirements:
>
> ---
> **Candidate #1**
> - Age: 28 | Nationality: Philippines | Religion: Christianity
> - Languages: English, Tagalog
> - Salary: SGD 650/month | Loan: SGD 800 (10 months)
> - Singapore Experience: Yes
> - Infant/Child Care: ✅ Experienced (age range: 0–6 years) | ✅ Willing
> - Elderly Care: ✅ Willing | ❌ No experience
> - Cooking: ✅ Experienced (Filipino, Western) | ✅ Willing
> - Housework: ✅ Experienced
> - Interview: Available by video call
> - Work History: Malaysia (2021–2023) – infant care, housekeeping
>
> 📋 View full profile: https://www.sunriselink.sg/helpers/42
>
> ---
> *(Candidates #2 and #3 follow in the same format)*
>
> To view full profiles with photos, or to schedule an interview, visit **https://www.sunriselink.sg** or contact Sunrise Link directly through the website.
> *Candidate names and contact details are not shown here for privacy reasons.*

---

### 场景 B：引导式搜索（雇主需求模糊）

**背景**：雇主只知道"要找女佣"，但没有具体想法。Agent 引导雇主梳理需求。

**典型对话**：

> **雇主**：I need to hire a domestic helper. Can you help me find one?
>
> **Agent**：Sure! Let me help you find the right match. A few quick questions:
>
> 1. **Childcare**: Do you need the helper to take care of children? If yes, how old are they?
> 2. **Elderly care**: Will the helper need to care for elderly family members?
> 3. **Cooking**: Do you need the helper to cook? Any specific cuisines (e.g. Chinese, Indian, Western)?
> 4. **Budget**: What's your monthly salary budget (SGD)?
>
> **雇主**：I have a 2-year-old and a 5-year-old. No elderly. She needs to cook Chinese food. Budget around SGD 650.
>
> **Agent**：Got it. Any preferences on nationality, language, or Singapore experience? Or should I search broadly?
>
> **雇主**：No strong preference, just make sure she speaks decent English.
>
> **Agent**：*(调用 skill，按条件查询，返回结果，格式同场景 A)*

---

### 场景 C：条件无结果

**背景**：雇主的条件过于严格，数据库中没有匹配的候选人。

**典型对话**：

> **Agent**：I couldn't find any available helpers matching all your requirements (Filipino, infant care experienced, salary ≤ SGD 550/month).
>
> Would you like me to:
> 1. Relax the salary range (e.g. up to SGD 650)?
> 2. Remove the nationality filter and search all nationalities?
> 3. Show helpers who are willing to do infant care but may not have prior experience?
>
> Or you can reach out directly to Sunrise Link for a more personalised consultation: **https://www.sunriselink.sg**

---

### 场景 D：雇主追问候选人详细信息

**背景**：雇主对某个候选人感兴趣，想了解更多。

**典型对话**：

> **雇主**：Tell me more about Candidate #1. What's her name and phone number?
>
> **Agent**：For privacy reasons, personal details like names and contact information are only available through Sunrise Link's official platform.
>
> You can view the full profile here: **https://www.sunriselink.sg/helpers/42**
>
> From there you can also request an interview or contact Sunrise Link to proceed with the hiring process.

---

## 3. 交互设计

### 3.1 两种搜索模式判断逻辑

```
用户输入
  │
  ├─ 包含明确筛选条件（国籍/技能/薪资等）
  │     └─ 直接执行结构化搜索
  │
  └─ 没有明确条件（只说"帮我找女佣"）
        └─ 进入引导式流程
             ├─ 第一轮：核心需求（必问，见 §3.2）
             └─ 第二轮：非核心需求（可选，见 §3.3）
```

### 3.2 引导式搜索：第一轮核心需求（必问）

以下四个问题在一条消息中一次性问出，不要逐条询问：

| # | 问题 | 目的 |
|---|------|------|
| 1 | 是否需要照顾婴幼儿/儿童？孩子年龄大概多大？ | 确定儿童照护需求及经验匹配 |
| 2 | 是否需要照顾老人？ | 确定老人照护需求 |
| 3 | 是否需要做饭？有无特定菜系要求？ | 确定烹饪需求 |
| 4 | 月薪预算范围是多少（SGD）？ | 过滤薪资范围 |

### 3.3 引导式搜索：第二轮非核心需求（可选）

第一轮回答后，在一条消息中询问：

> "Any preferences on the following? (You can skip any that don't matter to you)"

| # | 问题 | 默认行为 |
|---|------|---------|
| 1 | 国籍偏好？ | 不指定则广泛搜索所有国籍 |
| 2 | 语言要求？ | 不指定则不过滤 |
| 3 | 是否偏好有新加坡工作经验？ | 不指定则不过滤 |
| 4 | 宗教/饮食限制要求？（如需要非猪肉饮食） | 不指定则不过滤 |
| 5 | 年龄范围偏好？ | 不指定则不过滤 |

雇主明确回答"没有偏好"或"不介意"时，该字段不参与筛选。

### 3.4 无结果处理

当搜索结果为空时，agent 应：
1. 说明当前条件无匹配结果
2. 建议 2–3 种放宽条件的方式（如扩大薪资范围、去除国籍限制）
3. 提供 Sunrise Link 网站链接，建议雇主直接联系中介获得人工协助

### 3.5 隐私信息请求处理

当雇主询问候选人姓名、联系方式、照片等隐私信息时，agent 应：
1. 说明隐私原因，这些信息不通过 skill 提供
2. 引导至候选人档案页或 Sunrise Link 网站

---

## 4. 候选人信息展示规范

### 4.1 展示字段

以下信息在搜索结果中对雇主可见：

**基本资料**

| 字段 | 展示标签 | 示例值 |
|------|---------|--------|
| `age` | Age | 28 |
| `nationality` | Nationality | Philippines |
| `religion` | Religion | Christianity |
| `languages` | Languages | English, Tagalog |
| `salary` | Monthly Salary | SGD 650 |
| `loan` | Loan Amount | SGD 800（女佣欠中介的服务费，不由雇主承担） |
| `loanPeriod` | Loan Period | 10 months |
| `educationLevel` | Education | Secondary school |
| `maritalStatus` | Marital Status | Single |
| `monthlyRestDays` | Rest Days/Month | 4 days |
| `hasSgExperience` | Singapore Experience | Yes / No |
| `interview` | Interview Availability | By video call |

**技能资料**（SG 评估 + 海外评估，分别展示）

| 技能 | 展示内容 |
|------|---------|
| 照顾婴幼儿/儿童 | Experienced (age range) / Willing / Not willing |
| 照顾老人 | Experienced / Willing / Not willing |
| 照顾残障人士 | Experienced / Willing / Not willing |
| 家务 | Experienced / Willing / Not willing |
| 烹饪 | Experienced (cuisines: ...) / Willing / Not willing |

**工作经历**（最多两段）

| 字段 | 展示内容 |
|------|---------|
| `country` | 工作国家 |
| `workDuties` | 工作职责描述 |
| `dateFrom` / `dateTo` | 工作时间段 |

**档案链接**

| 字段 | 说明 |
|------|------|
| `profileUrl` | 候选人档案页（含照片、完整信息），需登录/联系中介查看；URL 附带 UTM 参数（见 §4.5） |
| `agencyUrl` | https://www.sunriselink.sg?utm_source=agent-skill&utm_medium=skill&utm_campaign=sg-helper-match |

### 4.2 隐私保护：明确不展示的字段

以下字段**绝对不得**出现在 skill 的任何输出中：

> ⚠️ **API 实现约束**：现有 `getHelpers()` 函数返回完整 `detail` JSONB（含以下所有禁止字段），**不得**在公开端点中直接调用。必须新写 `getPublicHelpers()` 在 SQL 查询层 SELECT 白名单字段，不依赖应用层过滤。

| 字段 | 原因 |
|------|------|
| `name` | 真实姓名，个人身份信息 |
| `photoUrl` | 照片，个人身份信息 |
| `dateOfBirth` | 精确出生日期（用 `age` 代替） |
| `homeCountryContact` | 家乡联系方式 |
| `homeCountryAddress` | 家乡住址 |
| `repatriationPort` | 遣返港口 |
| `placeOfBirth` | 出生地 |
| `sgEmployerFeedback1/2` | 雇主反馈（内部运营数据） |
| `sgMomPdfUrl` | MOM 文件链接 |
| `allergies` | 健康隐私 |
| `illnesses` | 健康隐私 |
| `physicalDisabilities` | 健康隐私 |

### 4.3 技能评分不对外展示

数据库中存储有 0–5 分的技能评分（`score`），**不在 skill 输出中展示**。原因：评分在实际操作中随意性较大，不能真实反映候选人技能水平，展示可能造成误导。

### 4.4 转化引导语（每次返回结果必须附带）

```
Found {X} candidates matching your requirements.

To view full profiles (with photos and complete background), schedule interviews,
or proceed with hiring, visit:
🌐 https://www.sunriselink.sg?utm_source=agent-skill&utm_medium=skill&utm_campaign=sg-helper-match

Sunrise Link is a licensed employment agency in Singapore.
Candidate names and contact details are available only through the official website.
```

---

### 4.5 UTM 追踪规范

所有从 skill 输出的链接均须附带以下 UTM 参数，以便在 sunriselink.sg 的网站分析工具中识别 skill 来源的流量和转化：

| 参数 | 值 | 说明 |
|------|----|------|
| `utm_source` | `agent-skill` | 来源标识：AI agent skill |
| `utm_medium` | `skill` | 渠道类型 |
| `utm_campaign` | `sg-helper-match` | 具体 skill 名称 |

**应用范围**：
- `profileUrl`：`https://www.sunriselink.sg/helpers/{id}?utm_source=agent-skill&utm_medium=skill&utm_campaign=sg-helper-match`
- `agencyUrl`（转化引导语中的链接）：同上，无 `/helpers/{id}` 路径部分
- 场景 C（无结果）和场景 D（隐私请求）中的引导链接：使用相同 UTM 参数

**目的**：通过 GA4 或同类工具，可以直接看到从 skill 渠道带来的访问量、候选人档案浏览量、以及最终的询盘/成交数，验证渠道是否有效。

---

## 5. 搜索过滤条件完整规范

### 5.1 基本字段过滤

| 筛选条件 | 可选值 | 说明 |
|---------|--------|------|
| 国籍 | Myanmar / India / Indonesia / Philippines / Bangladesh / Cambodia / Laos / Nepal | 单选 |
| 宗教 | Buddhism / Christianity / Islam / Hinduism / None | 单选 |
| 语言 | 任意语言名称 | 多选，overlaps 匹配（候选人语言列表与要求有交集即满足） |
| 年龄范围 | 最小年龄 / 最大年龄 | 数字，可只填一端 |
| 月薪范围 | 最低薪资 / 最高薪资（SGD） | 数字，可只填一端 |
| 新加坡经验 | 是 / 否 | 不指定则不过滤 |

### 5.2 技能字段过滤

| 技能 | 可过滤维度 | 说明 |
|------|-----------|------|
| 照顾婴幼儿/儿童 | 有意愿、有经验 | 可进一步说明儿童年龄段偏好 |
| 照顾老人 | 有意愿、有经验 | — |
| 照顾残障人士 | 有意愿、有经验 | — |
| 家务 | 有意愿、有经验 | — |
| 烹饪 | 有意愿、有经验、擅长菜系 | 菜系如：Chinese、Indian、Western、Malay 等 |

**筛选语义说明**：
- "有意愿"：候选人愿意做这项工作，但不一定有经验
- "有经验"：候选人经过正式评估，确认有该项工作的实际经验（优先级高于"有意愿"）
- 如雇主只要求"会做"，匹配"有意愿"即可；如要求"有经验"，则只匹配"有经验"的候选人

**不使用评分作为筛选条件**（见 §4.3）。

### 5.3 固定条件（不对外暴露）

- `status = available`：所有查询固定只返回当前可用的候选人

---

## 6. 返回数量

- 默认每次返回最多 **5 条**候选人
- 此数值由服务端控制，可在不发布新版 skill 的情况下调整
- 当符合条件的候选人超过 5 条时，返回结果并告知雇主总匹配数量，建议雇主联系 Sunrise Link 获取完整列表

---

## 7. Skill 分发与提交

### 7.1 分发渠道

| 平台 | 类型 | 说明 |
|------|------|------|
| [SkillsMP](https://skillsmp.com) | Skill 市场 | 最大的跨平台 skill 市场，66,500+ skills |
| [LobeHub Skills](https://lobehub.com/skills) | Skill 市场 | 支持标签分类浏览，适合发现 |
| [SkillHub](https://skillhub.club) | Skill 市场 | 7,000+ skills，经 AI 评估 |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | GitHub 列表 | 官方 awesome list，来自 Anthropic、Google 等团队 |
| [anthropics/skills](https://github.com/anthropics/skills) | GitHub 仓库 | Anthropic 官方 skills 仓库（需通过贡献流程） |
| [heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills) | GitHub 列表 | 跨平台 curated 列表 |

### 7.2 Skill 仓库

Skill 应托管在独立的公开 GitHub 仓库，建议命名：

```
sunriselink/sg-helper-match
```

包含：
- `SKILL.md`
- `scripts/search_helpers.py`
- `references/field_guide.md`
- `README.md`（面向开发者和用户的说明文档）
- `LICENSE`（MIT）

### 7.3 提交要求核查清单

提交到各平台前需确认：

- [ ] `SKILL.md` frontmatter 完整（name、description、license、metadata）
- [ ] `name` 字段全小写、用连字符、与目录名一致（`sg-helper-match`）
- [ ] `description` 清晰描述功能和触发场景（≤1024 字符）
- [ ] 脚本有明确的依赖说明（`compatibility` 字段）
- [ ] README 包含：功能说明、安装方式、使用示例、隐私说明
- [ ] 已在至少一个 agent 工具中测试通过（建议：Claude Code）
- [ ] API 端点可正常访问

---

## 8. 非功能需求

| 项目 | 要求 |
|------|------|
| 隐私合规 | 不返回任何 PII（个人身份信息），详见 §4.2 |
| 语言 | SKILL.md 及脚本英文；skill 行为语言随 agent 平台支持的语言 |
| 可用性依赖 | 依赖 Supabase 数据库 + Sunrise Link 公开 API 的正常运行 |
| 授权 | 候选人数据仅用于为雇主提供初筛参考，不得用于其他目的 |
