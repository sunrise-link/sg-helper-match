# 技术方案设计：Helper Matching Agent Skill

**版本**：v0.2
**日期**：2026-03-25
**状态**：方案已确认，开放项 2 已决策，含1个待决策开放项

---

## 1. Skill 文件结构

基于 [agentskills.io](https://agentskills.io) 开放标准：

```
sg-helper-match/
├── SKILL.md                  # Skill 入口：YAML frontmatter + 行为指令
├── scripts/
│   └── search_helpers.mjs    # 调用 API 的查询脚本（Node.js ESM）
└── references/
    └── field_guide.md        # 字段说明（agent 按需加载）
```

---

## 2. SKILL.md 结构

```yaml
---
name: sg-helper-match
description: >
  Search and match available domestic helpers (maids) from Sunrise Link's
  database in Singapore. Use this skill when the user wants to find, filter,
  or shortlist domestic helpers based on their household needs, budget, or
  specific skill requirements. Guides users through requirements gathering
  if no criteria are specified.
license: MIT
metadata:
  author: Sunrise Link
  website: https://www.sunriselink.sg
  version: 1.0.0
---
```

核心指令逻辑（英文，详见开发阶段完整实现）：

1. 检测雇主是否提供了明确筛选条件
2. 有条件 → 直接调用 `search_helpers.mjs` 执行查询
3. 无条件 → 按引导式流程收集需求后再调用
4. 格式化返回结果，附带转化引导语

---

## 3. 查询脚本：search_helpers.mjs

脚本接收命令行参数（JSON 字符串），调用 Sunrise Link 公开 API，返回结构化候选人列表。使用 Node.js ESM 格式，仅依赖内置 `fetch`（Node.js 18+ 原生支持），无需额外安装依赖。

**调用方式**

```bash
node search_helpers.mjs '{"nationality":"Philippines","minSalary":600,"maxSalary":700}'
```

**输入参数（JSON）**

```js
{
  // 基本过滤（可选）
  nationality: string | undefined,        // 'Philippines' | 'Myanmar' | ...
  religion: string | undefined,
  languages: string[] | undefined,        // overlaps 匹配
  minAge: number | undefined,
  maxAge: number | undefined,
  minSalary: number | undefined,          // SGD
  maxSalary: number | undefined,          // SGD
  hasSgExperience: boolean | undefined,

  // 技能过滤（可选，多条件为 AND 逻辑）
  needsInfantCare: boolean | undefined,           // willingness=true 或 experienced=true
  needsExperiencedInfantCare: boolean | undefined, // experienced=true
  infantAgeRange: string | undefined,             // 儿童年龄段描述（透传至结果，不作过滤）
  needsElderlyCare: boolean | undefined,
  needsExperiencedElderlyCare: boolean | undefined,
  needsDisabledCare: boolean | undefined,
  needsCooking: boolean | undefined,
  needsExperiencedCooking: boolean | undefined,
  preferredCuisines: string[] | undefined,
  needsHousework: boolean | undefined,

  // 分页（内部使用，外部不暴露）
  limit: number  // 服务端配置，默认 5
}
```

**输出格式（stdout，JSON）**

```js
{
  totalFound: number,
  returned: number,
  candidates: [
    {
      id: number,
      age: number,
      nationality: string,
      religion: string,
      languages: string[],
      salary: number,
      loan: number,
      loanPeriodMonths: number,
      educationLevel: string,
      maritalStatus: string,
      monthlyRestDays: number,
      hasSgExperience: boolean,
      interviewAvailability: string,
      skills: {
        sgEvaluated: {
          infantChildren: { willingness: boolean, experienced: boolean, ageRange: string },
          elderly:        { willingness: boolean, experienced: boolean },
          disabled:       { willingness: boolean, experienced: boolean },
          housework:      { willingness: boolean, experienced: boolean },
          cooking:        { willingness: boolean, experienced: boolean, cuisines: string[] }
        },
        overseasEvaluated: { /* 同上结构 */ }
      },
      workExperience: [
        { country: string, duties: string, dateFrom: string, dateTo: string }
      ],
      profileUrl: string,  // https://www.sunriselink.sg/helpers/{id}
    }
  ],
  agencyUrl: 'https://www.sunriselink.sg'
}
```

**运行环境要求**

| 项目    | 要求                                   |
| ------- | -------------------------------------- |
| Node.js | >= 18（内置 `fetch`，无需 node-fetch） |
| 依赖    | 无第三方依赖                           |
| 格式    | ESM（`.mjs`），`"type": "module"`      |

---

## 4. 开放项 1：API 接入方式（已决策）

**背景**：现有 `/api/helper/v1/helpers` 需要 `X-Token` + `X-Tenant-ID` 认证头，不适合嵌入 skill 中对外分发。需要新建专用的公开查询端点。

**方案对比**

| 方案                            | 描述                                                       | 优点                          | 缺点                             | 推荐度   |
| ------------------------------- | ---------------------------------------------------------- | ----------------------------- | -------------------------------- | -------- |
| **A：纯公开只读端点**           | 新建 `/api/public/v1/helpers`，无需任何认证                | 零安装摩擦，雇主直接用        | 无访问控制，可被爬取/滥用        | ⭐⭐     |
| **B：API Key 认证**             | 新建端点，skill 配置时填入 API Key                         | 有访问控制，可按 Key 追踪用量 | 雇主需配置，安装摩擦略高         | ⭐⭐⭐   |
| ✅ **C：Rate-limited 公开端点** | 公开但加速率限制（如每 IP 每分钟 10 次）+ CORS 限制        | 平衡开放性与防滥用            | 实现略复杂；对合法高频用户有限制 | ⭐⭐⭐⭐ |
| **D：方案 B + C 组合**          | 有 API Key 的用户享有更高频率限制，无 Key 的用户受严格限制 | 最灵活，兼顾易用性和安全性    | 实现最复杂                       | ⭐⭐⭐⭐ |

**决策：采用方案 C（v1）**

理由：AI agent 生态早期采用者对安装摩擦敏感，零配置是 skill 推广的关键。Rate limiting 足以防止爬取和滥用。API Key 机制可作为 v2 升级项，在有明确高频用户需求时再引入。

**实现规范**

```
GET /api/public/v1/helpers
```

| 限制项   | 规格                                                                            |
| -------- | ------------------------------------------------------------------------------- |
| 速率限制 | 每 IP 每分钟 20 次请求                                                          |
| CORS     | `Access-Control-Allow-Origin: *`，处理 OPTIONS preflight（AI agent 客户端需要） |
| 响应缓存 | 建议 `Cache-Control: public, max-age=60`，降低数据库压力                        |

**Rate limiting 实现要点**：

- IP 识别：使用 `x-vercel-forwarded-for` 请求头（Vercel 服务端设置，客户端无法伪造），不要用 `x-forwarded-for`（可被客户端伪造）
- Backing store：本地开发可用内存 `Map`（单实例），**Vercel 生产部署前必须换成 Vercel KV 或 Upstash Redis**——serverless 多实例下内存计数器无效，rate limiting 会静默失效

**数据库查询要点**：

- **不得调用现有 `getHelpers()` 函数**——该函数返回包含完整 `detail` JSONB 的对象，其中含 `name`、`photoUrl`、健康信息等 PII
- 必须新写 `getPublicHelpers()` 函数，在 SQL/Supabase 查询层 SELECT 白名单字段，不依赖应用层过滤
- 允许返回的字段白名单见 PRD §4.2 及本文档 §9

**v1 兼容性范围**：v1 只支持 Claude Code（SKILL.md 格式）；Cursor/ChatGPT 用户暂不支持——v2 再添加 OpenAI Tool Schema 格式。

---

## 5. 开放项 2：候选人档案页链接

**背景**：`https://www.sunriselink.sg` 目前无单独候选人档案页，skill 无法提供精准的个人档案链接。

**过渡方案**：`profileUrl` 暂时返回 `https://www.sunriselink.sg`（网站首页）

**目标格式**：`https://www.sunriselink.sg/helpers/{id}`

**依赖**：需前端开发 `/helpers/[id]` 公开展示页（不需要登录即可访问），展示脱敏后的候选人档案。

---

## 6. 开放项 3：技能字段 JSONB 查询性能（已决策）

**背景**：`skillsSg.*` 技能字段存储在 `detail` JSONB 列中，按技能过滤需要在 JSONB 内做条件查询。

**Supabase 支持的 JSONB 过滤方式**：

```sql
-- 示例：筛选有婴儿照护经验的候选人
SELECT * FROM helpers
WHERE detail->'skillsSg'->'infantsChildren'->>'experienced' = 'true'
  AND status = 'available';
```

**潜在问题**：JSONB 内部字段无法使用普通 B-tree 索引，大数据量时全表扫描性能较差。

**结论**：候选人数量级在几百人，JSONB 全表扫描完全可接受，**v1 不需要额外索引**。等数据量超过 5,000 再考虑 GIN 索引或提取独立列——现在加是过度设计。

---

## 7. 非功能技术需求

| 项目          | 要求                                                         |
| ------------- | ------------------------------------------------------------ |
| API 响应时间  | < 3s（含数据库查询）                                         |
| SKILL.md 语言 | 英文                                                         |
| 脚本语言      | Node.js 18+，ESM 格式（`.mjs`）                              |
| 返回数量配置  | 通过服务端环境变量 `PUBLIC_HELPER_SEARCH_LIMIT` 控制，默认 5 |
| 依赖          | 无第三方依赖，仅使用 Node.js 18+ 内置 `fetch`                |

---

## 8. 数据库表结构：helpers

表已通过 Supabase Dashboard 创建（2026-03-25）。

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
    detail          jsonb,
    photo_url       text,                              -- PII，不对外暴露
    supplier_id     bigint,
    is_deleted      boolean DEFAULT false NOT NULL,
    status          character varying(30)
);
```

### 字段分类

**顶层公开字段**（`getPublicHelpers()` 可直接 SELECT）：

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | bigint | 候选人 ID，用于构造 `profileUrl` |
| `age` | integer | 年龄 |
| `nationality` | varchar(50) | 国籍 |
| `religion` | varchar(50) | 宗教 |
| `salary` | numeric(10,2) | 月薪（SGD） |
| `loan` | numeric(10,2) | 服务费贷款金额（SGD） |
| `education_level` | varchar(50) | 教育程度 |
| `marital_status` | varchar(50) | 婚姻状况 |
| `monthly_rest_days` | integer | 每月休息天数 |
| `has_sg_experience` | boolean | 是否有新加坡工作经验 |
| `languages` | jsonb | 语言能力列表 |
| `status` | varchar(30) | 状态，查询固定过滤 `available` |

**`detail` JSONB 中的公开子字段**（通过 JSONB 路径查询，完整结构见 §9）：

| 路径 | 说明 |
|------|------|
| `detail->'skillsSg'` | 新加坡评估技能（`infantsChildren`、`elderly`、`disabled`、`housework`、`cooking`、`language`、`otherSkills`） |
| `detail->'skillsOverseas'` | 海外培训中心评估技能（同上结构） |
| `detail->'overseasExperience1'` | 第一段工作经历（`country`、`workDuties`、`dateFrom`、`dateTo`） |
| `detail->'overseasExperience2'` | 第二段工作经历（同上结构） |
| `detail->>'loanPeriod'` | 贷款期数（月） |
| `detail->>'interview'` | 面试方式（`notAvailable` / `byPhone` / `byVideo` / `inPerson`） |
| `detail->>'hasSgExperience'` | 是否有新加坡工作经验 |
| `detail->>'heightCm'` | 身高（cm） |
| `detail->>'weightKg'` | 体重（kg） |
| `detail->'foodPreferences'` | 饮食限制（`noPork`、`noBeef`、`others`） |
| `detail->>'numberOfChildren'` | 子女数量 |
| `detail->>'maritalStatus'` | 婚姻状况（`detail` 内的完整枚举值，顶层列为 varchar） |

**PII 字段（任何公开 API 响应中绝对不得出现）**：

| 来源 | 字段 |
|------|------|
| 顶层列 | `name`、`photo_url` |
| `detail` JSONB | `name`、`photoUrl`、`dateOfBirth`、`placeOfBirth`、`homeCountryAddress`、`repatriationPort`、`homeCountryContact`、`allergies`、`illnesses`、`physicalDisabilities`、`sgEmployerFeedback1`、`sgEmployerFeedback2`、`sgMomPdfUrl`、`supplierId` |
| 工作经历子字段 | `overseasExperience1.employer`、`overseasExperience2.employer` |
| 技能子字段 | 各技能的 `score`、`assessment`（不对外展示，见 PRD §4.3） |

### 查询示例

```sql
-- getPublicHelpers()：白名单字段查询示例
SELECT
  id, age, nationality, religion, salary, loan,
  education_level, marital_status, monthly_rest_days,
  has_sg_experience, languages,
  detail->'skillsSg'                                  AS skills_sg,
  detail->'skillsOverseas'                            AS skills_overseas,
  detail->'overseasExperience1'                       AS overseas_experience_1,
  detail->'overseasExperience2'                       AS overseas_experience_2,
  detail->>'loanPeriod'                               AS loan_period,
  detail->>'interview'                                AS interview,
  detail->>'heightCm'                                 AS height_cm,
  detail->>'weightKg'                                 AS weight_kg,
  detail->'foodPreferences'                           AS food_preferences,
  detail->>'numberOfChildren'                         AS number_of_children
FROM helpers
WHERE status = 'available'
  AND is_deleted = false
  -- 技能过滤示例（JSONB）：
  -- AND detail->'skillsSg'->'infantsChildren'->>'experienced' = 'true'
ORDER BY id
LIMIT 5;
```

> ⚠️ 技能的 `score`、`assessment` 字段虽然可以从 JSONB 中读出，但**不得**包含在 API 响应中（见 PRD §4.3）。在应用层构造响应时需手动剔除。工作经历中的 `employer` 字段同理。

---

## 9. `detail` JSONB 字段完整结构（HelperDetail）

`helpers.detail` 列存储完整的候选人档案，TypeScript 类型如下。开发时以此为准，区分公开字段与 PII。

### 9.1 顶层字段

| 字段 | 类型 | 公开 | 说明 |
|------|------|:----:|------|
| `id` | number | — | 同顶层列 `id`，冗余存储 |
| `name` | string | ❌ PII | 真实姓名 |
| `photoUrl` | string | ❌ PII | 照片 URL |
| `status` | string | — | 同顶层列 `status` |
| `dateOfBirth` | string | ❌ PII | 出生日期（YYYY-MM-DD） |
| `age` | number | ✅ | 年龄（同顶层列） |
| `placeOfBirth` | string | ❌ PII | 出生地 |
| `heightCm` | number | ✅ | 身高（cm） |
| `weightKg` | number | ✅ | 体重（kg） |
| `languages` | string[] | ✅ | 语言能力列表（同顶层列） |
| `salary` | number | ✅ | 月薪 SGD（同顶层列） |
| `loan` | number | ✅ | 服务费贷款金额 SGD（同顶层列） |
| `loanPeriod` | number | ✅ | 贷款期数（月） |
| `nationality` | enum | ✅ | 国籍（同顶层列） |
| `homeCountryAddress` | string | ❌ PII | 家乡住址 |
| `repatriationPort` | string | ❌ PII | 遣返港口 |
| `homeCountryContact` | string | ❌ PII | 家乡联系方式 |
| `religion` | enum | ✅ | 宗教信仰（同顶层列） |
| `educationLevel` | enum | ✅ | 教育程度（同顶层列） |
| `numberOfSiblings` | number | ✅ | 兄弟姐妹数量 |
| `maritalStatus` | enum | ✅ | 婚姻状况（同顶层列） |
| `numberOfChildren` | number | ✅ | 子女数量 |
| `childrenAges` | string | ✅ | 子女年龄描述 |
| `allergies` | string | ❌ PII | 过敏信息（健康隐私） |
| `illnesses` | object | ❌ PII | 疾病信息（健康隐私，见 §9.2） |
| `physicalDisabilities` | string | ❌ PII | 身体残疾信息（健康隐私） |
| `dietaryRestrictions` | string | ✅ | 饮食限制描述 |
| `foodPreferences` | object | ✅ | 饮食偏好（见 §9.3） |
| `monthlyRestDays` | number | ✅ | 每月休息天数（同顶层列） |
| `otherRemarks` | string | — | 其他备注（内部使用） |
| `evaluationMethodSg` | enum | ✅ | 新加坡评估方式 |
| `evaluationMethodOverseas` | enum | ✅ | 海外评估方式 |
| `skillsSg` | object | ✅ | 新加坡评估技能（见 §9.4） |
| `skillsOverseas` | object | ✅ | 海外培训中心评估技能（同 §9.4 结构） |
| `overseasExperience1` | object | ✅（部分） | 第一段工作经历（见 §9.5） |
| `overseasExperience2` | object | ✅（部分） | 第二段工作经历（见 §9.5） |
| `hasSgExperience` | boolean | ✅ | 是否有新加坡工作经验（同顶层列） |
| `sgEmployerFeedback1` | string | ❌ PII | 新加坡雇主反馈 1（内部运营数据） |
| `sgEmployerFeedback2` | string | ❌ PII | 新加坡雇主反馈 2（内部运营数据） |
| `sgMomPdfUrl` | string \| null | ❌ PII | MOM 文件链接 |
| `interview` | enum | ✅ | 面试方式（`notAvailable` / `byPhone` / `byVideo` / `inPerson`） |
| `finalRemarks` | string | — | 最终备注（内部使用） |
| `supplierId` | number | ❌ PII | 供应商 ID（内部运营数据） |

**`nationality` 枚举值**：`Myanmar` / `India` / `Indonesia` / `Philippines` / `Bangladesh` / `Cambodia` / `Laos` / `Nepal`

**`religion` 枚举值**：`Buddhism` / `Christianity` / `Islam` / `Hinduism` / `None`

**`educationLevel` 枚举值**：`Primary school` / `Secondary school` / `High school` / `University` / `Graduate`

**`maritalStatus` 枚举值**：`Single` / `Married` / `Divorced` / `Widowed`

**`evaluationMethod` 枚举值**：`byPhone` / `byVideo` / `inPerson` / `inPersonWithObservation`

---

### 9.2 `illnesses` 对象（❌ PII，不对外暴露）

```typescript
{
  mentalIllness: boolean;
  epilepsy: boolean;
  asthma: boolean;
  diabetes: boolean;
  hypertension: boolean;
  tuberculosis: boolean;
  heartDisease: boolean;
  malaria: boolean;
  operations: boolean;
  others: string;
}
```

---

### 9.3 `foodPreferences` 对象（✅ 公开）

```typescript
{
  noPork: boolean;   // 不吃猪肉
  noBeef: boolean;   // 不吃牛肉
  others: string;    // 其他饮食限制说明
}
```

---

### 9.4 `skillsSg` / `skillsOverseas` 对象（✅ 公开，但 `score`、`assessment` 不对外展示）

两个字段结构完全相同：

```typescript
{
  infantsChildren: {
    willingness: boolean;   // ✅ 公开
    experienced: boolean;   // ✅ 公开
    score: number;          // ❌ 不对外展示（PRD §4.3：评分随意性大，可能误导）
    assessment: string;     // ❌ 不对外展示
    ageRange: string;       // ✅ 公开（如 "0-6"）
  };
  elderly: {
    willingness: boolean;   // ✅
    experienced: boolean;   // ✅
    score: number;          // ❌
    assessment: string;     // ❌
  };
  disabled: {
    willingness: boolean;   // ✅
    experienced: boolean;   // ✅
    score: number;          // ❌
    assessment: string;     // ❌
  };
  housework: {
    willingness: boolean;   // ✅
    experienced: boolean;   // ✅
    score: number;          // ❌
    assessment: string;     // ❌
  };
  cooking: {
    willingness: boolean;   // ✅
    experienced: boolean;   // ✅
    score: number;          // ❌
    assessment: string;     // ❌
    cuisines: string[];     // ✅ 公开（如 ["Chinese", "Western"]）
  };
  language: {
    experienced: boolean;   // ✅
    score: number;          // ❌
    assessment: string;     // ❌
    languages: string[];    // ✅ 公开
  };
  otherSkills: {
    willingness: boolean;   // ✅
    experienced: boolean;   // ✅
    score: number;          // ❌
    assessment: string;     // ❌
    otherSkills: string;    // ✅ 公开
  };
}
```

---

### 9.5 `overseasExperience1` / `overseasExperience2` 对象

```typescript
{
  dateFrom: string;    // ✅ 公开
  dateTo: string;      // ✅ 公开
  country: string;     // ✅ 公开
  employer: string;    // ❌ 不对外展示（可还原个人工作关系）
  workDuties: string;  // ✅ 公开
  remarks: string;     // ❌ 不对外展示（内部备注）
}
```
