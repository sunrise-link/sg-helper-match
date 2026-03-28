# 开发计划：Helper Matching Agent Skill

**版本**：v1.0
**日期**：2026-03-25
**状态**：待开始

---

## 概览

本计划分为四个阶段，按依赖顺序排列：

| 阶段 | 内容 | 前置依赖 |
|------|------|---------|
| 一 | 数据库：helpers 表迁移 | 无 |
| 二 | 后端：公开 API 端点 | 阶段一 |
| 三 | 前台：候选人档案页 | 阶段一 |
| 四 | Skill 包：独立仓库 | 阶段二、三 |

---

## 阶段一：数据库迁移

**目标**：创建 `helpers` 表，存储候选人数据，供后续 API 和管理后台使用。

### 实际表结构（已通过 Supabase Dashboard 迁移）

```sql
CREATE TABLE public.helpers (
    id              bigint                NOT NULL,
    name            character varying(255) NOT NULL,   -- PII，不对外暴露
    age             integer,
    nationality     character varying(50),
    religion        character varying(50),
    salary          numeric(10,2),
    loan            numeric(10,2),
    education_level character varying(50),
    marital_status  character varying(50),
    monthly_rest_days integer,
    has_sg_experience boolean,
    create_time     bigint                NOT NULL,    -- Unix 时间戳（毫秒）
    update_time     bigint                NOT NULL,    -- Unix 时间戳（毫秒）
    languages       jsonb,
    detail          jsonb,                             -- 含技能、工作经历及更多 PII（见技术方案 §8）
    photo_url       text,                              -- PII，不对外暴露
    supplier_id     bigint,
    is_deleted      boolean DEFAULT false NOT NULL,
    status          character varying(30)
);
```

**字段分类说明**：
- 公开字段（可在 API 中 SELECT）：`id`、`age`、`nationality`、`religion`、`salary`、`loan`、`education_level`、`marital_status`、`monthly_rest_days`、`has_sg_experience`、`status`、`languages`（JSONB）
- `detail` JSONB 中的公开子字段：技能数据（`skillsSg`、`skillsOverseas`）、工作经历（`workExperience`）、`loanPeriodMonths`、`interviewAvailability`
- PII 字段（**绝对不得**出现在任何公开 API 响应中）：`name`、`photo_url`，以及 `detail` 中的 `dateOfBirth`、`homeCountryContact`、`homeCountryAddress`、`repatriationPort`、`placeOfBirth`、`sgEmployerFeedback1/2`、`sgMomPdfUrl`、`allergies`、`illnesses`、`physicalDisabilities`

### 任务列表

- [x] **1.1** helpers 表已通过 Supabase Dashboard 直接创建（未写入本地 migration 文件）
- [x] **1.2** 表结构验证完成
- [x] **1.3** 创建本地 migration（`20260325000000_create_helpers.sql`）并应用；重新生成 `src/types/database.ts`
- [x] **1.4** 录入 5 条测试数据（`supabase/seed_helpers.sql`），已导入本地数据库

---

## 阶段二：公开 API 端点

**目标**：实现 `GET /api/public/v1/helpers`，供 Skill 脚本调用。

### 任务列表

- [x] **2.1** 在 `src/lib/queries.ts` 中新增 `getPublicHelpers()` 函数
  - 在 SQL 查询层 **仅 SELECT 白名单字段**，绝对不查 PII 字段（见 PRD §4.2）
  - 固定过滤 `status = 'available'`
  - 支持参数：`nationality`、`religion`、`languages`（overlaps）、`minAge`/`maxAge`、`minSalary`/`maxSalary`、`hasSgExperience`
  - 支持技能参数（JSONB 查询）：`needsInfantCare`、`needsExperiencedInfantCare`、`needsElderlyCare`、`needsExperiencedElderlyCare`、`needsDisabledCare`、`needsCooking`、`needsExperiencedCooking`、`needsHousework`
  - `limit` 通过环境变量 `PUBLIC_HELPER_SEARCH_LIMIT` 控制，默认 5
  - 返回 `{ totalFound, returned, candidates[] }`
  - 同时新增 `getPublicHelperById()` 供阶段三档案页使用

- [x] **2.2** 创建 `src/app/api/public/v1/helpers/route.ts`
  - 解析 query string 参数，类型校验（数字解析、布尔值解析）
  - Rate limiting 实现：内存 `Map` 计数器（每 IP 每分钟 20 次）
  - CORS 响应头：`Access-Control-Allow-Origin: *`，处理 `OPTIONS` preflight
  - 响应缓存：`Cache-Control: public, max-age=60`
  - 错误处理：参数校验失败返回 400，rate limit 超限返回 429

- [x] **2.3** 创建 `src/app/api/public/v1/helpers/CLAUDE.md`

- [x] **2.4** 本地测试：用 `curl` 验证各过滤条件、rate limiting、CORS 响应头

---

## 阶段三：候选人档案展示页

**目标**：在网站前台实现 `/helpers/[id]` 页面，提供脱敏后的候选人信息，作为 Skill 结果中 `profileUrl` 的目标页。

### 任务列表

- [ ] **3.1** 在 `src/lib/queries.ts` 中新增 `getPublicHelperById(id: number)` 函数
  - 同样只 SELECT 白名单字段（与 `getPublicHelpers()` 一致）
  - 找不到或状态非 `available` 时返回 `null`

- [ ] **3.2** 创建英文档案页 `src/app/(en)/helpers/[id]/page.tsx`
  - 展示字段：对应 PRD §4.1 的全部展示字段
  - 不展示：姓名、照片、联系方式等 PII
  - 页面包含：基本资料、技能资料（SG 评估 + 海外评估）、工作经历
  - CTA 区块：引导联系 Sunrise Link（附 UTM 链接）
  - `not-found` 处理：id 不存在时展示友好提示页
  - SEO：`generateMetadata` 基于候选人基本信息生成 `<title>` 和 `<meta description>`

- [ ] **3.3** 创建中文档案页 `src/app/(zh)/zh/helpers/[id]/page.tsx`
  - 与英文页内容一致，UI 文案使用中文

- [ ] **3.4** 创建相关目录的 `CLAUDE.md` 文件

- [ ] **3.5** 本地验证：访问测试数据的档案页，确认字段展示正确，PII 不出现

---

## 阶段四：Skill 包

**目标**：制作可分发的 Skill 仓库内容，供提交到各大 Skill 平台。

### 仓库结构

```
sg-helper-match/          # 独立 GitHub 仓库 sunriselink/sg-helper-match
├── SKILL.md
├── scripts/
│   └── search_helpers.mjs
├── references/
│   └── field_guide.md
├── README.md
└── LICENSE
```

### 任务列表

- [ ] **4.1** 编写 `SKILL.md`
  - YAML frontmatter：`name`、`description`、`license`、`metadata`（见技术方案 §2）
  - 行为指令（英文）：
    1. 检测是否有明确筛选条件
    2. 有条件 → 直接调用 `search_helpers.mjs`
    3. 无条件 → 两轮引导问题（见 PRD §3.2 和 §3.3）收集需求后调用
    4. 格式化输出结果（见 PRD §4.1 字段展示规范）
    5. 附加转化引导语（见 PRD §4.4）
    6. 无结果时的降级处理（见 PRD §3.4）
    7. 隐私信息请求的处理（见 PRD §3.5）

- [ ] **4.2** 编写 `scripts/search_helpers.mjs`
  - Node.js 18+ ESM 格式，无第三方依赖
  - 接受 JSON 字符串命令行参数（见技术方案 §3 输入参数规范）
  - 调用 `GET /api/public/v1/helpers` 并格式化输出
  - stdout 输出 JSON（见技术方案 §3 输出格式规范）
  - API base URL 通过脚本内常量配置（`https://api.sunriselink.sg` 或直接 `https://www.sunriselink.sg`）

- [ ] **4.3** 编写 `references/field_guide.md`
  - 各字段含义说明（供 agent 按需加载）
  - 国籍可选值列表
  - 技能字段 `willingness` / `experienced` 语义说明

- [ ] **4.4** 编写 `README.md`
  - 面向开发者和用户：功能说明、安装方式、使用示例、隐私说明

- [ ] **4.5** 提交 checklist（发布前确认，见 PRD §7.3）

- [ ] **4.6** 在 Claude Code 中本地端对端测试：
  - 场景 A：结构化搜索（有明确条件）
  - 场景 B：引导式搜索（无条件）
  - 场景 C：无匹配结果
  - 场景 D：雇主询问隐私信息

---

## 阶段五：分发（内测完成后）

> 等阶段四本地测试通过、至少 3 个真实雇主试用反馈后再执行。

- [ ] **5.1** 创建 GitHub 仓库 `sunriselink/sg-helper-match`，推送 Skill 包
- [ ] **5.2** 提交至 SkillsMP、LobeHub、SkillHub（作为被动占位）
- [ ] **5.3** 在 `VoltAgent/awesome-agent-skills` 和 `heilcheng/awesome-agent-skills` 提交 PR
- [ ] **5.4** 主动渠道：在新加坡科技圈 Facebook Expat 群、LinkedIn 科技圈发布

---

## 环境变量

部署时需配置以下环境变量（添加到 `.env.local` 和 Vercel 项目设置）：

| 变量名 | 说明 | 默认值 |
|--------|------|--------|
| `PUBLIC_HELPER_SEARCH_LIMIT` | 公开 API 每次返回最大候选人数量 | `5` |
| `UPSTASH_REDIS_REST_URL` | Vercel 生产 rate limiting（Upstash Redis） | — |
| `UPSTASH_REDIS_REST_TOKEN` | Vercel 生产 rate limiting（Upstash Redis） | — |

---

## 当前进度

- [x] 需求文档（PRD v0.2）
- [x] 技术方案（TECH_DESIGN v0.2）
- [x] 商业诊断报告
- [x] 开发计划
- [x] 阶段一：数据库迁移（migration 已写入本地，TypeScript 类型已生成，测试数据已录入）
- [x] 阶段二：公开 API 端点（getPublicHelpers、getPublicHelperById、/api/public/v1/helpers，本地 curl 验证通过）
- [ ] 阶段三：候选人档案页
- [ ] 阶段四：Skill 包
- [ ] 阶段五：分发
