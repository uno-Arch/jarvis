# DESIGN 架构设计文档 - JARVIS_MVP

> 创建时间: 2026-08-01
> 阶段: 阶段2 Architect (架构阶段)
> 文档性质: 系统设计蓝图，指导后续编码实现

---

## 0. 设计原则

| 原则 | 说明 |
|------|------|
| **KISS** | 优先选择最简单能工作的方案，不为未来可能的功能过度设计 |
| **本地优先** | 所有计算、存储、配置都在用户本机 `D:\JARVIS\`，不依赖云服务器 |
| **渐进式** | Phase 2 手势/更多工具只需要加模块，不需要推翻核心架构 |
| **可观测** | 每一步操作有日志，出错能定位到是哪个模块 |
| **零依赖外部服务** | 除了用户配置的 LLM API，JARVIS 本身不连任何其他服务器 |

---

## 1. 整体系统架构图

```mermaid
C4Context
    title JARVIS MVP 系统架构总览 (C4 Context)

    Person(user, "用户", "使用 JARVIS 的个人用户<br>电脑: Windows 10/11<br>浏览器: Chrome/Edge")
    System(jarvis, "JARVIS 应用", "D:\\JARVIS\\ 本地部署的<br>多模态 AI 智能助手<br>Next.js 15 + TypeScript")

    System_Ext(llm, "大语言模型 API", "OpenAI GPT-4o / GPT-4o-mini<br>Anthropic Claude 3.5<br>(用户填 Key 任选)")
    System_Ext(search, "Web 搜索 API", "免费公开搜索接口<br>(Brave / DuckDuckGo)")
    System_Ext(calendar, "日历服务 API", "飞书日历 Open API<br>Google Calendar API")
    System_Ext(image, "图像生成 API", "OpenAI DALL-E 3<br>复用 GPT 的 Key")
    System_Ext(webhook, "外部 Webhook 源", "GitHub / 其他系统<br>POST 请求触发工作流")
    SystemDb(db, "SQLite 数据库文件", "D:\\JARVIS\\data\\jarvis.db<br>(单文件, 零配置)")

    Rel(user, jarvis, "使用", "HTTPS? No - http://localhost:3000<br>浏览器 + 麦克风 + 摄像头(预留)")
    Rel(jarvis, llm, "调用", "HTTPS REST / SSE<br>聊天、视觉、工具调用")
    Rel(jarvis, search, "调用", "HTTPS REST<br>联网搜索")
    Rel(jarvis, calendar, "调用", "HTTPS REST / OAuth2<br>读/写日程")
    Rel(jarvis, image, "调用", "HTTPS REST<br>生成图像")
    Rel(webhook, jarvis, "触发工作流", "HTTPS POST<br>/api/workflow/webhook/[id]")
    Rel(jarvis, db, "读写", "本地文件IO<br>better-sqlite3 + Drizzle")
```

---

## 2. 分层架构设计

```mermaid
graph TD
    subgraph "用户端 (Browser - Chrome/Edge)"
        U1[UI 展示层<br>React Components]
        U2[交互控制层<br>Hooks + Zustand]
        U3[浏览器 API<br>Web Speech / MediaDevices]
    end

    subgraph "JARVIS 本地服务器 (Next.js 15 - localhost:3000)"
        subgraph "A. 路由层 App Router"
            A1[页面路由 Pages<br>/ - 聊天<br>/calendar - 日历<br>/automation - 工作流<br>/settings - 设置]
            A2[API 路由 API Routes<br>/api/chat/*<br>/api/tools/*<br>/api/image/*<br>/api/workflow/*<br>/api/auth/*]
        end

        subgraph "B. 业务逻辑层 lib/"
            B1[AI 模块 ai/<br>Vercel AI SDK 封装<br>Personality Prompts<br>Tool Calling]
            B2[工作流引擎 workflow/<br>Scheduler 调度<br>Engine 状态机<br>Steps 步骤实现]
            B3[工具集 tools/<br>Web 搜索<br>文件读写<br>日历集成]
            B4[多模态模块 multimodal/<br>语音 voice 封装<br>图像 image 识别+生成]
            B5[记忆模块 memory/<br>短期上下文管理<br>长期记忆提取存储]
        end

        subgraph "C. 数据访问层 db/"
            C1[Drizzle ORM Schema 定义]
            C2[CRUD Repository 封装]
        end
    end

    subgraph "D. 外部依赖 & 存储"
        D1[SQLite 单文件<br>D:\JARVIS\data\jarvis.db]
        D2[LLM Provider<br>OpenAI / Anthropic]
        D3[搜索 / 日历 / 图像 API]
        D4[.env.local<br>API Key 配置文件]
    end

    U1 --> A1
    U2 --> A2
    U3 --> U2

    A1 --> B1
    A2 --> B1
    A2 --> B2
    A2 --> B3
    A2 --> B4
    B1 --> B3
    B1 --> B4
    B1 --> B5
    B2 --> B1
    B2 --> B3
    B2 --> B4

    B1 --> C2
    B2 --> C2
    B3 --> C2
    B5 --> C2
    C2 --> C1
    C1 --> D1
    B1 --> D2
    B3 --> D3
    B4 --> D3
    A2 --> D4
```

---

## 3. 分层职责详述

| 层 | 路径 | 核心职责 | 不做什么 |
|----|------|----------|----------|
| **A1 页面路由** | `app/*/page.tsx` | 组合组件、传 props、页面级布局、SEO元数据 | 不写业务逻辑 |
| **A2 API 路由** | `app/api/*/route.ts` | 解析请求、鉴权、调用业务层、返回响应、错误转友好提示 | 不直接访问数据库、不写 Prompt |
| **B1 AI 模块** | `lib/ai/` | 构造 System Prompt (JARVIS/FRIDAY)、注册工具、调用 LLM、解析工具调用、流处理 | 不关心 UI 状态 |
| **B2 工作流引擎** | `lib/workflow/` | Cron 调度、节点状态机、串行/分支/重试、变量传递、日志落库 | 不直接渲染 UI |
| **B3 工具集** | `lib/tools/` | 纯函数式实现：搜索/文件/日历，输入输出结构化 | 不管理会话状态 |
| **B4 多模态模块** | `lib/voice/` + `lib/image/` | 浏览器端语音封装、图像压缩转base64、DALL-E请求封装 | 不处理对话逻辑 |
| **B5 记忆模块** | `lib/memory/` | 从对话中抽取记忆点、写入长期记忆库、注入 Prompt 上下文 | 不做 LLM 调用（用AI模块辅助） |
| **C 数据访问层** | `lib/db/` | 表结构定义、类型化 CRUD、事务管理 | 不做业务校验 |

---

## 4. 核心模块依赖关系图

```mermaid
graph LR
    %% 节点形状：圆角矩形=模块, 数据库用圆柱
    DB[(jarvis.db<br>SQLite)]
    ENV[(.env.local<br>API Keys)]

    %% 数据层
    DB_SCHEMA[lib/db/schema.ts<br>表结构]
    DB_REPO[lib/db/repo.ts<br>CRUD 封装]

    %% 业务层
    AI[lib/ai/ AI 模块]
    TOOLS[lib/tools/ 工具集]
    MEMORY[lib/memory/ 记忆]
    VOICE[lib/voice/ 语音]
    IMAGE[lib/image/ 图像]
    WORKFLOW[lib/workflow/ 工作流引擎]

    %% API 层
    API_CHAT[/api/chat/]
    API_TOOLS[/api/tools/]
    API_IMAGE[/api/image/]
    API_WORKFLOW[/api/workflow/]
    API_AUTH[/api/auth/]

    %% 页面层
    PAGE_CHAT[/ - 聊天页]
    PAGE_CAL[/calendar - 日历页]
    PAGE_AUTO[/automation - 自动化页]
    PAGE_SET[/settings - 设置页]

    %% 组件层
    COMP[components/* UI 组件]

    %% === 依赖线 ===
    DB_SCHEMA --> DB
    DB_REPO --> DB_SCHEMA

    AI --> DB_REPO
    AI --> TOOLS
    AI --> IMAGE
    AI --> MEMORY
    AI --> ENV

    TOOLS --> ENV

    WORKFLOW --> AI
    WORKFLOW --> TOOLS
    WORKFLOW --> IMAGE
    WORKFLOW --> VOICE
    WORKFLOW --> DB_REPO

    MEMORY --> DB_REPO
    IMAGE --> ENV
    %% VOICE 纯浏览器端，无服务端依赖

    API_CHAT --> AI
    API_TOOLS --> TOOLS
    API_IMAGE --> IMAGE
    API_WORKFLOW --> WORKFLOW
    API_AUTH --> DB_REPO

    PAGE_CHAT --> COMP
    PAGE_CHAT --> API_CHAT
    PAGE_CAL --> COMP
    PAGE_CAL --> API_TOOLS
    PAGE_AUTO --> COMP
    PAGE_AUTO --> API_WORKFLOW
    PAGE_SET --> COMP
    PAGE_SET --> API_AUTH
```

> **依赖方向规则**：上层可以依赖下层，同层之间只能左→右方向（API依赖业务，业务依赖数据，不能反向）。浏览器端组件只能通过 API Routes 访问服务端，不直接连数据库。

---

## 5. 模块内部组件详述

### 5.1 lib/ai/ AI 模块
```
lib/ai/
├── client.ts              # Vercel AI SDK Provider 工厂（根据当前人格选OpenAI/Anthropic）
├── personalities/
│   ├── jarvis.ts          # JARVIS 系统提示词（含口头禅、称呼、性格描述）
│   └── friday.ts          # FRIDAY 系统提示词
├── tool-registry.ts       # 注册所有可用工具（搜索/文件/日历/画图）给 AI SDK
├── chat-stream.ts         # 核心聊天流处理（含工具调用的多轮循环）
├── memory-injector.ts     # 在 Prompt 前面注入长期记忆 + 最近30轮上下文
└── confidence.ts          # 置信度计算（回答带几分确定性，生成能量条百分比）
```

### 5.2 lib/workflow/ 工作流引擎
```
lib/workflow/
├── types.ts               # Workflow / Node / Edge / Log / Trigger 类型定义
├── scheduler.ts           # node-cron 封装：启动/停止/重启恢复（从DB读已启用的定时任务）
├── engine.ts              # 状态机执行引擎：串行/条件分支/并行/循环/重试(最多3次)
├── step-registry.ts       # 注册所有步骤类型（AI/工具/通知/判断/等待）
├── steps/
│   ├── ai-step.ts         # 调用AI
│   ├── tool-step.ts       # 调用工具
│   ├── notify-step.ts     # 浏览器通知 + 语音播报
│   ├── condition-step.ts  # 条件分支 if/else
│   └── delay-step.ts      # 延迟等待
├── templates/             # 5 个官方模板（JSON 格式）
│   ├── daily-morning.json
│   ├── meeting-reminder.json
│   ├── weekly-report.json
│   ├── github-pr.json
│   └── countdown.json
└── webhook-handler.ts     # Webhook 入口：验签 → 触发对应工作流
```

### 5.3 components/ 组件层
```
components/
├── chat/
│   ├── ChatSidebar.tsx      # 左栏会话列表（新建/删除/切换）
│   ├── ChatWindow.tsx       # 右栏消息容器（滚动加载历史）
│   ├── MessageBubble.tsx    # 单条消息（AI/用户/图片/文件 + 置信度能量条 + 4操作按钮）
│   ├── QuickChips.tsx       # 5个快捷命令芯片
│   ├── Composer.tsx         # 底部输入框（含🗣️麦克风 + ➕上传文件/图片）
│   └── StreamText.tsx       # AI 消息逐字扫描显示动效组件
├── workflow/
│   ├── WorkflowList.tsx     # 卡片式工作流列表
│   ├── FlowEditor.tsx       # React Flow 拖拽编辑器
│   ├── BlockPalette.tsx     # 左侧积木块库
│   ├── PropertyPanel.tsx    # 右侧参数面板
│   ├── TemplatePicker.tsx   # 5个官方模板一键导入
│   └── RunLogViewer.tsx     # 执行日志详情（步骤级）
├── theme/
│   ├── ThemeProvider.tsx    # Tailwind 主题提供者（深色HUD/浅色 双主题 + 人格联动色）
│   ├── HudShell.tsx         # 全局HUD外壳（边框/角饰/扫描线/状态标签）
│   ├── HudLoading.tsx       # 启动动画（圆形扫描环 + 粒子战甲分析圈）
│   └── ThemeToggle.tsx      # 右上角主题切换按钮
├── voice/
│   ├── MicButton.tsx        # 麦克风按钮 + 录音脉冲动画
│   └── PlaybackBar.tsx      # 朗读进度 + 逐词高亮
├── image/
│   ├── ImageUploader.tsx    # 图片上传（含预览+大小限制）
│   └── ImageViewer.tsx      # 点击放大看图
└── ui/                      # shadcn/ui 导入的基础组件（Button/Dialog/Toast…）
```

---

## 6. API 接口契约定义

### 6.1 对话 / 聊天接口

#### `POST /api/chat` — 发起新消息对话（流式 SSE 响应）
```typescript
// ============ REQUEST ============
interface ChatRequest {
  sessionId?: string         // 新建会话不传，已有会话传
  personality: 'jarvis' | 'friday'
  messages: ChatMessage[]    // 完整消息数组（含本轮用户消息）
  attachedFiles?: AttachedFile[]  // 本次带的文件/图片
}

interface ChatMessage {
  role: 'user' | 'assistant' | 'system'
  content: string
  images?: string[]          // base64 data URLs (用户发的图)
  tool_calls?: ToolCall[]    // AI发起的工具调用
  tool_results?: ToolResult[] // 工具返回结果
  timestamp: number
}

// ============ RESPONSE (SSE 流式) ============
// Event: message-start   { sessionId, messageId }
// Event: text-delta      { delta: string }           // 文字增量
// Event: tool-call-start { toolName, input }          // 开始调工具
// Event: tool-call-end   { toolName, output, success }
// Event: image-gen-delta { url, progressPercent }     // 画图进度
// Event: confidence      { value: 0~100 }             // 置信度能量条
// Event: memory-save     { key, value }               // 有新记忆点存入
// Event: message-end     { fullText }
// Event: error           { code, message }            // 出错
```

---

### 6.2 工具 / 外部能力接口

#### `POST /api/tools/search` — Web 搜索
```typescript
interface SearchRequest { query: string; maxResults?: number }
interface SearchResponse {
  results: Array<{
    title: string
    url: string
    snippet: string
    sourceIcon?: string
  }>
  latencyMs: number
}
```

#### `POST /api/tools/file/read` — 读取上传文件内容
```typescript
// multipart/form-data, file 字段
interface FileReadResponse {
  fileName: string
  contentType: string
  textContent: string   // 纯文本 / 从 pdf/docx 提取的文本
  summary?: string      // 太长时 AI 帮摘要
}
```

#### `GET /api/tools/calendar/events` — 拉取日程
```typescript
interface CalendarQuery {
  rangeStart: ISOString
  rangeEnd: ISOString
  source: 'local' | 'feishu' | 'google' | 'all'
}
interface CalendarEvent {
  id: string
  source: 'local' | 'feishu' | 'google'
  title: string
  startTime: ISOString
  endTime: ISOString
  location?: string
  attendees?: string[]
  color?: string
}
```

---

### 6.3 图像接口

#### `POST /api/image/generate` — DALL-E 画图
```typescript
interface ImageGenRequest {
  prompt: string
  size: '1024x1024' | '1792x1024' | '1024x1792'
  style: 'vivid' | 'natural'
  count: 1 | 2 | 3 | 4
  confirmCost: boolean       // 用户已确认成本
}
interface ImageGenResponse {
  images: Array<{
    url: string              // OpenAI 返回的临时 URL（服务端也下载到 public/temp/ 留30天）
    revisedPrompt: string    // DALL-E 实际用的提示词
  }>
  costUsd: number            // 实际扣费
}
```

---

### 6.4 工作流接口

#### `GET /api/workflow` — 列出所有工作流
#### `POST /api/workflow` — 新建工作流
#### `PUT /api/workflow/:id` — 保存工作流
```typescript
interface Workflow {
  id: string
  name: string
  description: string
  enabled: boolean
  trigger:
    | { type: 'cron'; cronExpr: string; timezone: 'Asia/Shanghai' }
    | { type: 'webhook'; webhookSecret: string }   // 生成唯一 URL
    | { type: 'manual' }
  nodes: WorkflowNode[]         // React Flow 节点
  edges: WorkflowEdge[]         // React Flow 连线
  createdAt: ISOString
  updatedAt: ISOString
  lastRunAt?: ISOString
  lastRunStatus?: 'success' | 'failed' | 'running'
}
```

#### `POST /api/workflow/:id/run` — 立即手动运行
#### `GET /api/workflow/:id/logs` — 执行日志列表
#### `POST /api/workflow/webhook/:webhookId` — Webhook 接收端点（公开 URL，不鉴权但验签）
```typescript
// Request: 任意 JSON body
// Response: { accepted: true, workflowRunId: string }
// 工作流内用 {{ webhook.body.xxx }} 引用请求体字段
```

---

### 6.5 认证 / 设置接口

#### `POST /api/auth/login` — 密码登录（开启密码保护时才需要）
#### `GET /api/settings` — 读取所有设置（API Key 的值返回「****掩码」不回明文）
#### `PUT /api/settings` — 保存设置
```typescript
interface Settings {
  // 通用
  passwordHash?: string
  autoLogin: boolean
  defaultPersonality: 'jarvis' | 'friday'
  theme: 'dark-hud' | 'light-clean'
  userNickname: string   // JARVIS叫您什么
  userAvatarBase64?: string

  // LLM
  openaiApiKey?: string
  openaiModel: 'gpt-4o-mini' | 'gpt-4o'
  anthropicApiKey?: string
  anthropicModel: 'claude-3-5-sonnet-latest'

  // 日历
  feishuAppId?: string
  feishuAppSecret?: string
  googleOAuthToken?: string

  // 语音 - JARVIS
  jarvisVoiceName: string
  jarvisVoiceRate: number     // 0.5 ~ 2.0, default 0.9
  jarvisVoicePitch: number    // 0 ~ 2, default 0.8
  jarvisVoiceVolume: number   // 0 ~ 1

  // 语音 - FRIDAY
  fridayVoiceName: string
  fridayVoiceRate: number     // default 1.05
  fridayVoicePitch: number    // default 1.1
  fridayVoiceVolume: number
  autoSpeakNewMessage: boolean

  // 图像生成
  defaultImageSize: '1024x1024' | '1792x1024' | '1024x1792'
  defaultImageStyle: 'vivid' | 'natural'
  confirmImageCost: boolean
}
```

---

## 7. 数据库表结构设计 (SQLite + Drizzle ORM)

```mermaid
erDiagram
    SESSIONS ||--o{ MESSAGES : has
    SESSIONS }o--|| PERSONALITIES : uses
    MESSAGES ||--o{ MESSAGE_ATTACHMENTS : has
    SETTINGS {
        singleton_id INTEGER PK "固定 1，只有一行"
    }
    LONG_TERM_MEMORY {
        用户长期记忆点
    }
    WORKFLOWS ||--o{ WORKFLOW_RUNS : has
    WORKFLOW_RUNS ||--o{ WORKFLOW_STEP_LOGS : has
    CALENDAR_EVENTS_LOCAL {
        本地日程表
    }

    SESSIONS {
        id TEXT PK "uuid"
        title TEXT "会话标题，AI自动生成"
        personality TEXT "jarvis | friday"
        created_at INTEGER "unix ms"
        updated_at INTEGER
        pinned INTEGER "0/1 是否置顶"
        deleted_at INTEGER "软删除"
    }

    MESSAGES {
        id TEXT PK
        session_id TEXT FK
        role TEXT "user/assistant/system"
        content TEXT
        confidence INTEGER "0~100 置信度"
        images_json TEXT "base64数组 JSON"
        tool_calls_json TEXT "工具调用 JSON"
        tool_results_json TEXT "工具结果 JSON"
        cost_usd REAL "本条费用估算"
        created_at INTEGER
    }

    MESSAGE_ATTACHMENTS {
        id TEXT PK
        message_id TEXT FK
        type TEXT "file/image"
        name TEXT
        mime_type TEXT
        size_bytes INTEGER
        stored_path TEXT "data/attachments/... 本地路径"
        created_at INTEGER
    }

    LONG_TERM_MEMORY {
        id INTEGER PK AUTO
        key TEXT "记忆类别 / 关键词"
        value TEXT "记忆内容"
        source_message_id TEXT FK "源自哪条对话"
        importance INTEGER "1~5 重要度，AI给分"
        created_at INTEGER
        last_accessed_at INTEGER
    }

    WORKFLOWS {
        id TEXT PK
        name TEXT
        description TEXT
        enabled INTEGER "0/1"
        trigger_type TEXT "cron|webhook|manual"
        trigger_config_json TEXT "cron表达式 / webhookSecret"
        nodes_json TEXT "React Flow 节点"
        edges_json TEXT "React Flow 连线"
        created_at INTEGER
        updated_at INTEGER
        last_run_at INTEGER
        last_run_status TEXT "success|failed"
    }

    WORKFLOW_RUNS {
        id TEXT PK
        workflow_id TEXT FK
        trigger_type TEXT
        trigger_source TEXT "手动/cron时间/webhookIP"
        started_at INTEGER
        ended_at INTEGER
        status TEXT "success|failed|running|cancelled"
        total_steps INTEGER
        passed_steps INTEGER
        error_message TEXT
        variables_json TEXT "本次运行所有变量快照"
    }

    WORKFLOW_STEP_LOGS {
        id INTEGER PK AUTO
        run_id TEXT FK
        step_id TEXT "工作流里的节点ID"
        step_name TEXT
        step_type TEXT "ai/tool/notify/condition/delay"
        input_json TEXT
        output_json TEXT
        started_at INTEGER
        ended_at INTEGER
        status TEXT "success|failed|skipped"
        retry_count INTEGER
        error_message TEXT
    }

    CALENDAR_EVENTS_LOCAL {
        id TEXT PK
        title TEXT
        description TEXT
        start_time INTEGER
        end_time INTEGER
        location TEXT
        color TEXT
        recurrence_json TEXT "重复规则 RRULE"
        created_at INTEGER
        updated_at INTEGER
    }
```

> **设计说明**：
> - 所有时间戳用 Unix 毫秒整数 (INTEGER)，避免 SQLite 时区陷阱
> - JSON 字段用 `_json` 后缀命名，运行时通过 Drizzle customType 自动 parse/stringify
> - 软删除：只用 `deleted_at`，实际不删数据（用户随时能找回历史）
> - 成本字段 (`cost_usd`) 只估算，服务端每次调用后累加，帮用户算花费
> - **预留摄像头表**（Phase 2 手势用）：`GESTURE_PRESETS` / `CAMERA_LOGS` — 建库时先不建表，Phase 2 迁移再加

---

## 8. 核心数据流图

### 8.1 用户发消息 → AI 回复（含工具调用循环）

```mermaid
sequenceDiagram
    participant U as 浏览器端
    participant API as /api/chat
    participant AI as lib/ai/chat-stream
    participant MEM as lib/memory
    participant REG as lib/ai/tool-registry
    participant TOOL as lib/tools/*
    participant LLM as OpenAI/Anthropic
    participant DB as SQLite

    U->>API: POST { messages, personality, 附件 }
    API->>MEM: 注入长期记忆 + 最近30轮上下文
    MEM-->>API: 完整 Prompt
    API->>AI: 开始流式调用
    AI->>REG: 注册 JARVIS/FRIDAY 系统提示词 + 所有工具
    AI->>LLM: SSE 发送 Prompt + 工具定义

    LLM-->>AI: Event=text-delta (增量文字)
    AI-->>U: 转发 text-delta → 显示逐字扫描
    Note over AI,LLM: 🔁 可能进入工具调用循环

    alt AI 决定调用 Web 搜索
        LLM-->>AI: Event=tool-call-start (search)
        AI-->>U: 转发 tool-call-start
        AI->>TOOL: search()
        TOOL-->>AI: search results
        AI-->>U: tool-call-end
        AI->>LLM: 把搜索结果拼回 messages 继续问
        LLM-->>AI: 继续 text-delta
    end

    alt AI 决定生成图片
        LLM-->>AI: tool-call-start (image_generate)
        AI->>AI: 弹成本确认提示
        U-->>AI: 已确认(上次请求带了标记)
        AI->>LLM: DALL-E REST 生成
        LLM-->>AI: 图片URLs
        AI-->>U: image-gen-delta + 最终URL
    end

    AI->>AI: 计算 confidence 置信度
    AI-->>U: confidence (能量条 %)
    alt 检测到值得长期记住的信息
        AI->>MEM: 分析要存什么记忆
        MEM->>DB: INSERT long_term_memory
        AI-->>U: memory-save (不打扰用户,后台存)
    end
    AI->>DB: 保存消息 + 本轮 cost_usd
    AI-->>U: message-end
```

### 8.2 工作流定时触发数据流（每天早上 8:00 跑每日晨报）

```mermaid
sequenceDiagram
    participant CRON as node-cron 调度器
    participant ENG as lib/workflow/engine
    participant STEPS as 步骤执行
    participant NOTIFY as 通知+朗读
    participant DB as SQLite
    participant U as 浏览器(Service Worker)

    Note over CRON: 每日 08:00:00 Asia/Shanghai 触发
    CRON->>DB: 查 enabled=true + trigger=cron 的工作流
    DB-->>CRON: [每日晨报 workflow]
    CRON->>ENG: engine.run(workflowId, trigger="cron")
    ENG->>DB: INSERT workflow_runs (status=running)

    Note over ENG,STEPS: 步骤1: Web搜索 "今日新闻+北京天气"
    ENG->>STEPS: 执行 Step_1 (tool=search)
    STEPS-->>ENG: 输出 = 搜索结果文本

    Note over ENG,STEPS: 步骤2: AI 总结成简报
    ENG->>STEPS: 执行 Step_2 (ai=LLM) 输入=步骤1输出
    STEPS-->>ENG: 输出 = 300字简报

    Note over ENG,STEPS: 步骤3: 朗读+浏览器通知
    ENG->>STEPS: 执行 Step_3 (notify) 输入=简报
    STEPS->>DB: 存待通知队列 (notify_queue 表)
    ENG->>DB: workflow_runs = success, steps_logs 逐条落库

    Note over U,NOTIFY: 浏览器轮询 /api/notify/poll (或 SSE)
    U->>NOTIFY: 拉到今日简报通知
    NOTIFY-->>U: 弹浏览器通知 + 调用语音朗读 简报内容
```

---

## 9. 异常处理策略

### 9.1 异常分层处理原则
| 层 | 异常处理方式 | 用户看到的效果 |
|----|--------------|----------------|
| **浏览器 UI** | React ErrorBoundary + Toast | 出错位置显示红色HUD警告块 + "先生，XXX 出错了，重试一下？" |
| **API Routes** | try/catch 所有业务层，转标准 JSON Error | 返回 `{ ok: false, code, message, canRetry }` + 对应HTTP状态码 |
| **业务层 lib/** | 抛自定义 Error（带 code），**不直接操作 UI** | 由 API 层转友好提示 |
| **数据库** | Drizzle 事务失败自动回滚 + 日志 | 用户感知"数据保存失败，刚才的操作没生效" |
| **外部 API** | 统一 `withRetry()` 封装：超时=30s，可重试错误自动重试最多2次 | 仍失败？显示"连接 XX API 失败，您检查下网络或 Key" |

### 9.2 常见错误码表
| HTTP 码 | code | 场景 | 用户提示 |
|---------|------|------|----------|
| 400 | `INVALID_INPUT` | 请求体格式错 | "请求格式不对，刷新页面试试" |
| 401 | `AUTH_REQUIRED` | 开了密码但没登录 | 自动跳登录页 |
| 403 | `API_KEY_MISSING` | 没配 LLM Key | 弹窗跳设置页，提示"先填 OpenAI API Key 才能对话" |
| 429 | `RATE_LIMITED` | 外部 API 限流 | "XX 服务有点忙，等 30 秒再试（您的额度可能用完了）" |
| 500 | `LLM_ERROR` | LLM 返回了错误 | "AI 服务开小差了：{具体信息}。换个模型或稍后再试" |
| 500 | `SEARCH_DOWN` | 搜索 API 挂了 | "搜索服务暂时不可用，稍后重试" |
| 500 | `DB_CORRUPTED` | SQLite 打不开 | 最严重：提示"数据库文件损坏，我们帮您恢复了最近一次备份（如果有的话）" |
| 504 | `TIMEOUT` | 任何外部调用超过 60s | "请求超时了，可能网络慢，重试一下" |

### 9.3 关键容错设计
1. **数据库自动备份**：每次启动 JARVIS 时，如果 jarvis.db > 1MB，自动复制一份 `data/backups/jarvis-YYYYMMDD-HHMM.db`，最多保留 7 天
2. **外部 API 降级链**：OpenAI 挂了 → 自动切 Anthropic（如果用户配了两个 Key）→ 再失败才抛错
3. **工作流失败告警**：定时工作流执行失败 → 下次打开页面时弹 HUD 警告"工作流【每日晨报】昨天执行失败，点此看日志"
4. **用户输入超长保护**：用户消息 + 附件 > 8000 token → 自动截断前面的对话，保留最新 + 长期记忆，不崩溃
5. **图片上传保护**：>10MB 自动前端压缩到 <10MB（Canvas API）再上传，不提示用户就默默处理

---

## 10. Phase 2 手势互动预留接口

```typescript
// ========== 架构预留（现在只写类型 + 空模块文件，Phase 2 实现） ==========
// components/gesture/ (Phase 2 再创建文件)
//   - CameraFeed.tsx          : 摄像头视频画面 + 手部检测点叠加
//   - GestureOverlay.tsx      : 识别到的手势结果可视化 (挥手/竖拇指…)
//   - useHandTracking.ts      : MediaPipe Hands Hook 封装
// lib/gesture/ (Phase 2)
//   - types.ts                : GestureName = 'wave' | 'thumbs_up' | 'thumbs_down' | 'point_left' …
//   - recognizer.ts           : 手部关键点 → 手势名映射规则
//   - bindings.ts             : 手势名 → JARVIS 动作映射（wave=打开新会话, thumbs_up=确认生成图片…）
```

---

## 11. 架构质量门控检查

- [x] 整体架构图 (C4 Context) 清晰可追溯
- [x] 5 层分层设计 + 职责明确 + 依赖方向正确
- [x] 核心模块依赖关系图无循环依赖
- [x] 3 大业务模块（AI / 工作流 / 组件）内部子组件完整
- [x] 10+ API 接口契约定义（含 Req/Resp 类型 + SSE 事件列表）
- [x] 10 张数据库表 ER 图设计合理，软删除 + JSON 字段命名规范
- [x] 2 张核心数据流图（聊天 / 工作流定时）覆盖主路径
- [x] 异常处理：5 层处理原则 + 8 错误码表 + 5 个容错方案
- [x] Phase 2 手势接口预留类型，不阻塞当前开发
- [x] 所有设计与 CONSENSUS 文档 F1~F20 功能一一对应

---

## 12. 功能 → 设计对应速查表

| F 编号 | 功能名称 | 主要设计模块（定位速查） |
|--------|----------|--------------------------|
| F1 启动 | 启动访问 | components/theme/HudLoading, .bat 脚本 |
| F2 登录 | 认证 | /api/auth, Settings.passwordHash |
| F3 聊天界面 | 聊天界面 | components/chat/* |
| F4 多轮对话 | 对话 | /api/chat, sessions 表, messages 表 |
| F5 上下文记忆 | 记忆 | lib/memory, long_term_memory 表 |
| F6 LLM 接入 | LLM 多Provider | lib/ai/client.ts (AI SDK工厂) |
| F7 Web搜索 | 搜索工具 | lib/tools/search, /api/tools/search |
| F8 文件读写 | 文件工具 | lib/tools/file, message_attachments 表 |
| F9 日历 | 日历工具 | lib/tools/calendar, calendar_events_local 表 |
| F10 双人格 | 人格系统 | lib/ai/personalities/*, Settings.defaultPersonality |
| F11 HUD主题 | 主题系统 | components/theme/*, tailwind.config 双主题 |
| F12 设置页 | 设置表 | /api/settings, Settings 类型（单例表） |
| F13 数据备份 | 存储导出 | §9.3 自动备份 + 设置页导出按钮 |
| F14 语音输入 | 语音识别 | components/voice/MicButton, Web Speech API (浏览器端) |
| F15 语音输出 | 语音合成 | components/voice/PlaybackBar, Settings 双人格音色 |
| F16 图像识别 | 视觉能力 | messages.images_json + lib/ai (LLM 多模态) |
| F17 图像生成 | DALL-E | lib/image, /api/image/generate |
| F18 工作流引擎 | 引擎+调度 | lib/workflow/scheduler.ts + engine.ts |
| F19 可视化编辑器 | 编辑器+模板 | components/workflow/FlowEditor, templates/*.json |
| F20 执行日志 | 日志管理 | workflow_runs + workflow_step_logs 表 |
| Phase 2 | 手势互动 | §10 预留 lib/gesture/ + components/gesture/ |

> ✅ 以上 20 功能全部有对应的设计落点，无遗漏。
