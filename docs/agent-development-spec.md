# 21 天回忆曲线刷题记录器 Agent 开发文档

## 1. 产品一句话

这是一个本地优先的桌面学习工具，用来记录已经学会的算法题、system design 案例、getcrack.io 题目，并按照 `1 / 3 / 7 / 14 / 21` 天复习节奏自动生成每日复习队列。

核心不是做笔记系统，而是让用户用最低摩擦完成三件事：

1. 录入一个已经学会的内容。
2. 每天打开后看到今天该复习什么。
3. 复习后只点 `通过` 或 `没过`。

## 2. 产品原则

### 低摩擦优先

用户有 ADHD 倾向，任何需要持续填写复杂字段的设计都会降低长期使用率。

默认设计原则：

- 不要求写长笔记。
- 不要求给每次复习打复杂分数。
- 不强迫用户区分“模糊”“不会”“半会”。
- 不把工具做成完整 LMS。
- 首页直接服务今天要做的事。

### 录入即学会

用户只会在已经理解、做会、学会之后录入内容。

所以系统不需要 Day 0 复习任务。录入当天只作为 `learned_at`，第一次复习从 Day 1 开始。

### 自用优先，可开源

目标是个人桌面工具，后续可以开放到 GitHub。默认数据本地存储，不依赖云账号。

## 3. 目标用户

唯一核心用户是作者本人。

学习来源：

- NeetCode：算法题。
- System design 网站：按案例学习。
- getcrack.io：Networking、计算机基础、Quant Developer 相关题目。
- 未来可能扩展到书籍章节、课程章节、知识块。

## 4. MVP 范围

### 必须有

- 今日复习列表。
- 逾期复习列表。
- 新内容录入。
- 链接粘贴后自动尝试解析题目信息。
- 手动编辑解析结果。
- `通过` / `没过` 两个复习动作。
- 21 天复习调度。
- 本地数据持久化。
- 基础筛选：来源、类型、标签、状态。
- 简单统计：今日待复习、逾期、进行中、已掌握。

### 暂不做

- 社交功能。
- 排行榜。
- 云同步。
- 复杂笔记编辑器。
- 每次 attempt 的耗时统计。
- 多用户。
- 完整 Anki 算法。
- 自动从 NeetCode/getcrack 批量同步所有历史记录。

## 5. 核心对象模型

统一数据对象叫 `LearningItem`。

### LearningItem

```ts
type LearningItemType =
  | "leetcode_problem"
  | "system_design_case"
  | "getcrack_question"
  | "book_chapter"
  | "knowledge_block";

type LearningSource =
  | "neetcode"
  | "leetcode"
  | "system_design_site"
  | "getcrack"
  | "manual"
  | "book"
  | "other";

type LearningStatus =
  | "active"
  | "mastered"
  | "paused"
  | "archived";

type ReviewStage = 1 | 3 | 7 | 14 | 21;

interface LearningItem {
  id: string;
  title: string;
  type: LearningItemType;
  source: LearningSource;
  url?: string;

  // Optional source metadata
  external_id?: string;
  difficulty?: "easy" | "medium" | "hard" | "unknown";
  categories: string[];
  tags: string[];

  // Review lifecycle
  status: LearningStatus;
  learned_at: string; // ISO date, local day
  current_stage: ReviewStage | null;
  next_review_at: string | null; // ISO date, local day
  completed_review_stages: ReviewStage[];

  // Low-friction notes
  note?: string;
  mistake_note?: string;

  created_at: string;
  updated_at: string;
}
```

### ReviewEvent

```ts
type ReviewResult = "pass" | "fail" | "skip";

interface ReviewEvent {
  id: string;
  item_id: string;
  scheduled_stage: ReviewStage;
  scheduled_for: string; // ISO date
  reviewed_at: string; // ISO datetime
  result: ReviewResult;
  note?: string;
}
```

`ReviewEvent` 用来保留历史，不参与用户主要交互。用户主界面只看 `LearningItem` 的当前状态。

## 6. 复习调度规则

### 复习曲线

固定节点：

```ts
const REVIEW_STAGES = [1, 3, 7, 14, 21] as const;
```

录入时：

```ts
learned_at = today
current_stage = 1
next_review_at = learned_at + 1 day
status = "active"
completed_review_stages = []
```

### 通过

用户点击 `通过`：

1. 创建一条 `ReviewEvent(result="pass")`。
2. 把当前 stage 加入 `completed_review_stages`。
3. 如果当前 stage 是 `21`：
   - `status = "mastered"`
   - `current_stage = null`
   - `next_review_at = null`
4. 否则进入下一个 stage：
   - `current_stage = next stage`
   - `next_review_at = learned_at + next stage days`

注意：下一个复习日期始终基于 `learned_at`，不是基于今天。这样 21 天曲线稳定、可解释。

### 没过

用户点击 `没过`：

1. 创建一条 `ReviewEvent(result="fail")`。
2. 重新开始一轮 21 天流程：
   - `learned_at = today`
   - `current_stage = 1`
   - `next_review_at = today + 1 day`
   - `completed_review_stages = []`
   - `status = "active"`
3. 保留历史 `ReviewEvent`，不要删除旧记录。

理由：用户录入时默认已经学会。如果之后没过，说明记忆没有稳定，应重新进入巩固周期。

### 跳过

MVP 可以支持 `skip`，但不要把它放在主按钮区。

如果支持，作为二级操作：

- 创建 `ReviewEvent(result="skip")`
- `next_review_at = tomorrow`
- `current_stage` 不变

主按钮仍然只有：

- `通过`
- `没过`

## 7. 页面结构

### 首页：Today

首页必须直接展示今天行动项。

模块：

- 顶部统计：
  - 今日待复习
  - 逾期
  - 进行中
  - 已掌握
- 复习列表：
  - 逾期项优先
  - 今日项其次
  - 每个 item 显示：标题、来源、类型、stage、标签、链接按钮
- 快速添加入口：
  - 粘贴链接输入框
  - 手动添加按钮

每张复习卡片的主操作：

- 打开链接
- 通过
- 没过
- 可选：一句话笔记输入框

### 添加页或添加弹窗

最常用流程：

1. 用户粘贴 URL。
2. App 调用 Agent ingestion。
3. 显示解析结果。
4. 用户确认或轻量编辑。
5. 保存。

字段：

- title
- type
- source
- url
- difficulty
- categories
- tags
- note

不要要求所有字段必填。必填只有：

- title
- type
- source

### Library

用于查找历史内容。

功能：

- 搜索标题。
- 按 source/type/status/tag 过滤。
- 查看 item 详情。
- 手动修改 item。
- 暂停/归档 item。

### Settings

MVP 设置项：

- 数据库位置显示。
- 导出 JSON。
- 导入 JSON。
- Agent ingestion 开关。
- Pi integration 模式：
  - `disabled`
  - `rpc`
  - `sdk`
  - `extension`

## 8. Agent Ingestion 设计

### 目标

用户粘贴链接后，系统尽可能自动填好记录，减少手动输入。

输入：

```ts
interface IngestRequest {
  url: string;
  user_hint?: string;
}
```

输出：

```ts
interface IngestResult {
  ok: boolean;
  item?: {
    title: string;
    type: LearningItemType;
    source: LearningSource;
    url: string;
    external_id?: string;
    difficulty?: "easy" | "medium" | "hard" | "unknown";
    categories: string[];
    tags: string[];
    summary?: string;
  };
  confidence: number; // 0-1
  warnings: string[];
  raw_text_excerpt?: string;
}
```

### Source 推断规则

URL 包含：

- `neetcode.io` -> source `neetcode`, type `leetcode_problem`
- `leetcode.com` -> source `leetcode`, type `leetcode_problem`
- `getcrack.io` -> source `getcrack`, type `getcrack_question`
- system design 网站域名 -> source `system_design_site`, type `system_design_case`
- 其他 -> source `other`, type `knowledge_block`

### Agent 失败时

Agent ingestion 失败不能阻塞录入。

失败时：

- 保留 URL。
- title 用 URL slug 生成初始值。
- source/type 根据 URL 做 best effort。
- 显示 warning。
- 允许用户手动保存。

## 9. Pi Coding Agent 集成设计

本地 Pi 信息：

- CLI 包：`@mariozechner/pi-coding-agent`
- 当前版本：`0.67.3`
- 全局配置目录：`~/.pi/agent`
- 项目级配置目录：`.pi/`

### 推荐集成顺序

MVP 推荐从 RPC 开始，而不是一开始写深度 SDK 集成。

原因：

- RPC 模式语言无关。
- 桌面 App 可以作为独立进程启动 `pi --mode rpc --no-session`。
- JSONL 协议清晰，容易调试。
- 后续可以迁移到 SDK 而不改变 app 的 `AgentIngestionService` 接口。

### RPC 启动方式

```bash
pi --mode rpc --no-session
```

向 stdin 发送：

```json
{"id":"ingest-1","type":"prompt","message":"..."}
```

从 stdout 读取 JSONL event，直到 `agent_end`，然后用 `get_last_assistant_text` 获取最终文本。

### Agent prompt 要求

App 发送给 Pi 的 prompt 必须要求只返回 JSON，不要返回解释文本。

Prompt 模板：

```text
You are extracting metadata for a personal 21-day review tracker.

Given this URL:
{{url}}

Use available local tools if needed. If the page requires login, use the local browser/session if available. Do not expose cookies, tokens, or secrets.

Return only JSON matching this TypeScript shape:
{
  "ok": true,
  "item": {
    "title": "string",
    "type": "leetcode_problem | system_design_case | getcrack_question | book_chapter | knowledge_block",
    "source": "neetcode | leetcode | system_design_site | getcrack | manual | book | other",
    "url": "string",
    "external_id": "string optional",
    "difficulty": "easy | medium | hard | unknown",
    "categories": ["string"],
    "tags": ["string"],
    "summary": "string optional"
  },
  "confidence": 0.0,
  "warnings": []
}

If extraction fails, return:
{
  "ok": false,
  "confidence": 0,
  "warnings": ["reason"]
}
```

### Project skill

后续可以在项目里创建：

```text
.pi/skills/link-ingestion/SKILL.md
```

Skill 目标：

- 识别 NeetCode、LeetCode、getcrack、system design 链接。
- 读取页面标题和主要内容。
- 输出 `IngestResult` JSON。
- 永远不读取、打印、总结 credential 文件。
- 如果页面需要登录，优先通过用户本地浏览器状态完成，不把 cookie 放进上下文。

### Project extension

后续可以在项目里创建：

```text
.pi/extensions/link-ingestion.ts
```

Extension 目标：

- 注册一个 custom tool，例如 `extract_learning_item_from_url`。
- 让 Pi 可以调用浏览器、HTTP fetch、DOM parser 或用户提供的本地自动化能力。
- 返回结构化 JSON。

MVP 不强依赖这个 extension。先用 RPC prompt 跑通，再把高频逻辑沉淀成 skill/extension。

## 10. 数据存储建议

推荐 SQLite。

原因：

- 本地优先。
- 支持查询和过滤。
- 比 JSON 更适合后续统计。
- 仍然容易导出为 JSON。
- 桌面 App 生态支持好。

### 表结构草案

```sql
CREATE TABLE learning_items (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  type TEXT NOT NULL,
  source TEXT NOT NULL,
  url TEXT,
  external_id TEXT,
  difficulty TEXT,
  categories_json TEXT NOT NULL DEFAULT '[]',
  tags_json TEXT NOT NULL DEFAULT '[]',
  status TEXT NOT NULL,
  learned_at TEXT NOT NULL,
  current_stage INTEGER,
  next_review_at TEXT,
  completed_review_stages_json TEXT NOT NULL DEFAULT '[]',
  note TEXT,
  mistake_note TEXT,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);

CREATE TABLE review_events (
  id TEXT PRIMARY KEY,
  item_id TEXT NOT NULL,
  scheduled_stage INTEGER NOT NULL,
  scheduled_for TEXT NOT NULL,
  reviewed_at TEXT NOT NULL,
  result TEXT NOT NULL,
  note TEXT,
  FOREIGN KEY (item_id) REFERENCES learning_items(id)
);

CREATE INDEX idx_learning_items_next_review
  ON learning_items(status, next_review_at);

CREATE INDEX idx_learning_items_source_type
  ON learning_items(source, type);

CREATE INDEX idx_review_events_item
  ON review_events(item_id, reviewed_at);
```

## 11. 技术栈建议

### 推荐

- Desktop shell: Tauri
- Frontend: React + TypeScript
- Styling: Tailwind CSS + shadcn/ui
- DB: SQLite
- Query layer: simple repository/service layer,不要过早引入复杂状态管理
- Agent: Pi RPC first, Pi SDK later

### 备选

- Electron + React：开发更熟悉但体积更大。
- Local web app：更简单，但不完全是桌面工具。

默认推荐 Tauri，因为它适合自用桌面工具和开源发布。

## 12. Service 边界

### ReviewScheduler

负责纯调度逻辑。

函数：

```ts
createNewItemSchedule(today): Pick<LearningItem, "learned_at" | "current_stage" | "next_review_at" | "completed_review_stages" | "status">
applyPass(item, today): LearningItemPatch
applyFail(item, today): LearningItemPatch
getDueItems(today): LearningItem[]
```

这个模块必须有单元测试。

### LearningItemRepository

负责 SQLite 读写。

### AgentIngestionService

负责链接解析。

接口：

```ts
interface AgentIngestionService {
  ingestUrl(request: IngestRequest): Promise<IngestResult>;
}
```

实现：

- `NoopAgentIngestionService`
- `PiRpcIngestionService`
- 未来：`PiSdkIngestionService`

### ImportExportService

负责 JSON 导入导出。

## 13. MVP 验收标准

### 添加内容

- 用户可以手动添加一条 NeetCode 题目。
- 用户可以粘贴 URL，系统自动尝试生成标题/source/type。
- Agent 失败时仍然可以保存。
- 保存后 item 的第一次复习日期是明天。

### 今日复习

- 今天到期的 item 出现在首页。
- 逾期 item 出现在首页并优先显示。
- 点击 `通过` 后进入下一个 stage。
- Day 21 点击 `通过` 后变成 mastered。
- 点击 `没过` 后重新开始 Day 1，下一次复习是明天。

### 数据

- 重启 App 后数据仍存在。
- 可以导出 JSON。
- 可以从 JSON 导入。

### Agent

- 没有 Pi 时 App 能正常使用。
- 有 Pi 时可以通过 RPC 尝试解析链接。
- Agent 返回无效 JSON 时，App 有错误处理和手动 fallback。

## 14. 测试重点

必须测试：

- 新 item 调度。
- 每个 stage 的 pass 行为。
- Day 21 mastered 行为。
- fail 重置行为。
- overdue 查询。
- Agent 返回 malformed JSON 的 fallback。
- JSON export/import roundtrip。

示例测试用例：

```ts
it("schedules a new item for day 1 after learned_at")
it("advances from day 1 to day 3 on pass")
it("marks item mastered after passing day 21")
it("resets to day 1 tomorrow on fail")
it("lists overdue items before today items")
it("falls back to manual draft when agent ingestion fails")
```

## 15. 后续版本方向

### V1.1

- 批量导入 NeetCode list。
- 批量导入 getcrack question list。
- 更多统计：source/tag 掌握情况。
- 长期复习开关：45/90/180 天。

### V1.2

- Pi project skill: `link-ingestion`。
- Pi project extension: `extract_learning_item_from_url`。
- 更稳定的浏览器自动化。

### V1.3

- 书籍章节模式。
- Markdown 笔记附件。
- GitHub-friendly 数据导出。

## 16. Agent 开发顺序建议

1. 初始化 Tauri + React + TypeScript 项目。
2. 建 SQLite schema 和 repository。
3. 写 `ReviewScheduler` 及单元测试。
4. 做 Today 首页。
5. 做手动添加流程。
6. 做复习动作：通过/没过。
7. 做 Library 搜索过滤。
8. 做 JSON 导入导出。
9. 接 Pi RPC ingestion。
10. 增加 `.pi/skills/link-ingestion` 或 `.pi/extensions/link-ingestion.ts`。

开发时不要先做复杂 UI。先保证调度逻辑和低摩擦 workflow 可用。

## 17. 非目标和风险

### 非目标

- 不保证 21 天后永久记住。
- 不替代 NeetCode/getcrack/system design 网站。
- 不保存题目完整版权内容，默认只保存标题、链接、标签、个人笔记和摘要。

### 风险

- getcrack/NeetCode 页面结构变化会影响自动解析。
- 登录态和 cookie 自动化要避免泄露凭据。
- Agent 解析不稳定，所以必须有手动 fallback。
- 如果记录字段过多，用户会弃用。

## 18. 最重要的实现约束

这个产品的成功标准不是功能多，而是用户每天愿意打开。

任何新增功能都必须回答：

1. 是否减少记录摩擦？
2. 是否让今天该复习什么更清楚？
3. 是否避免把用户拖进维护系统本身？

如果答案不是明确的 yes，MVP 不做。
