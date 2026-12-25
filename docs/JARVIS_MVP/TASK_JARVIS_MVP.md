# TASK 任务拆分文档 - JARVIS_MVP

> 创建时间: 2026-08-01
> 阶段: 阶段3 Atomize (原子化任务拆分)
> 拆分原则: 自底向上，每层依赖下层完成；每个任务可独立编译、独立验收、复杂度可控

---

## 0. 任务层级总览

```mermaid
graph TD
    subgraph "Layer 0 - 项目脚手架"
        T1["T1 项目初始化<br>(package.json/脚本/README)"]
        T2["T2 数据库层<br>(Schema + CRUD + 备份)"]
        T3["T3 认证与设置<br>(Auth + Settings API)"]
        T4["T4 主题系统<br>(双主题 + HUD外壳 + 字体)"]
    end

    subgraph "Layer 1 - 对话核心"
        T5["T5 聊天 UI<br>(侧栏/输入框/消息气泡)"]
        T6["T6 聊天 API<br>(/api/chat + AI SDK + 人格)"]
        T7["T7 记忆模块<br>(短期上下文 + 长期记忆)"]
        T8["T8 消息增强<br>(置信度条/重生成/复制)"]
    end

    subgraph "Layer 2 - 三大工具"
        T9["T9 Web 搜索工具"]
        T10["T10 文件读取工具"]
        T11["T11 日历集成<br>(本地+飞书+Google)"]
    end

    subgraph "Layer 3 - 多模态"
        T12["T12 语音输入输出<br>(双音色预设)"]
        T13["T13 图像识别<br>(上传图给AI看)"]
        T14["T14 图像生成<br>(DALL-E + 成本确认)"]
    end

    subgraph "Layer 4 - 工作流自动化"
        T15["T15 工作流引擎 Core<br>(状态机 + 步骤注册表)"]
        T16["T16 调度器与Webhook<br>(cron + webhook端点)"]
        T17["T17 可视化编辑器<br>(React Flow + 5模板)"]
        T18["T18 工作流列表与日志<br>(卡片+日志详情+重跑)"]
    end

    subgraph "Layer 5 - 整合与交付"
        T19["T19 HUD 细节打磨<br>(启动动画/扫描线/快捷芯片)"]
        T20["T20 全量验收与文档<br>(测试+README+一键脚本)"]
    end

    %% === Layer 0 无依赖 ===
    T1 --> T2
    T1 --> T4
    T2 --> T3
    T4 --> T5

    %% === Layer 1 ===
    T3 --> T6
    T5 --> T6
    T6 --> T7
    T6 --> T8

    %% === Layer 2 依赖 Layer 1 的 T6 ===
    T6 --> T9
    T6 --> T10
    T2 --> T11
    T3 --> T11

    %% === Layer 3 依赖 Layer 1 ===
    T5 --> T12
    T8 --> T12
    T5 --> T13
    T6 --> T13
    T6 --> T14
    T3 --> T14

    %% === Layer 4 依赖 Layer 1~3 ===
    T2 --> T15
    T6 --> T15
    T9 --> T15
    T10 --> T15
    T11 --> T15
    T12 --> T15
    T14 --> T15
    T15 --> T16
    T15 --> T17
    T15 --> T18
    T17 --> T18

    %% === Layer 5 ===
    T12 --> T19
    T14 --> T19
    T18 --> T20
    T19 --> T20
```

> **并行开发策略**：同一 Layer 内的无依赖任务可以并行开干。
> - Layer 0 内：T1→T2→T3 串行；T1→T4 可与 T2/T3 并行
> - Layer 2 内：T9/T10/T11 三者互不依赖 → **3路并行**
> - Layer 3 内：T12/T13/T14 三者互不依赖 → **3路并行**
> - Layer 4 内：T17/T18 可与 T16 并行

---

## 1. 每个原子任务详述 (T1 ~ T20)

### 🔧 T1: 项目初始化 & 脚手架

| 维度 | 内容 |
|------|------|
| **输入契约** | 空目录 `D:\JARVIS\`，Windows 系统，用户已装 Node.js ≥ 20 |
| **交付物** | `D:\JARVIS\` 完整项目脚手架 |
| **输出契约** | 1. `package.json` + `pnpm-lock.yaml`（Next.js 15 / TypeScript 5 / Tailwind / shadcn/ui / Vercel AI SDK / Drizzle / better-sqlite3 / node-cron / React Flow / Zustand / NextAuth）<br>2. `next.config.ts` + `tsconfig.json` + `tailwind.config.ts` + `.gitignore`<br>3. `启动JARVIS.bat` + `停止JARVIS.bat` 两个脚本（脚本顶部有路径变量可改）<br>4. `.env.example`（列出所有 Key 名称，不带真实值）<br>5. `README.md` 第一章：Node/pnpm 安装图文步骤 + 启动流程 |
| **实现约束** | - Node.js ≥ 20，pnpm ≥ 9（如没装 pnpm，脚本里自动用 npm 也能跑）<br>- 所有路径硬编码相对路径，不写死 C 盘<br>- shadcn/ui 基础组件（Button / Dialog / Input / Toast / DropdownMenu）先用 CLI 导入 |
| **前置依赖** | 无 |
| **后置依赖** | T2、T3、T4 |
| **验收标准** | `D:\JARVIS\` 里 `pnpm install` 能无报错通过；`pnpm dev` 启动后访问 `localhost:3000` 能看到 "Hello JARVIS" 占位页 |
| **优先级** | 🔴 P0 |

---

### 🔧 T2: 数据库层 (Schema + CRUD + 自动备份)

| 维度 | 内容 |
|------|------|
| **输入契约** | T1 已完成，Drizzle + better-sqlite3 已装 |
| **交付物** | `lib/db/` 下所有文件 |
| **输出契约** | 1. `schema.ts`：10 张表严格按 §7 ER 图字段定义（sessions / messages / message_attachments / long_term_memory / workflows / workflow_runs / workflow_step_logs / calendar_events_local / settings / notify_queue）<br>2. `repo.ts`：每张表的 CRUD 函数 + 类型化返回值 + 事务封装<br>3. `init.ts`：首次运行自动建表 + 自动插入 settings 单例行（默认值见 §6.5 Settings）<br>4. `backup.ts`：启动时自动备份 `jarvis.db` 到 `data/backups/`，保留最近 7 天 |
| **实现约束** | - 所有时间戳用 Unix ms INTEGER<br>- JSON 字段用 Drizzle customType 自动 parse/stringify<br>- 数据库文件路径：`process.env.DATABASE_PATH ?? path.join(process.cwd(), 'data/jarvis.db')` |
| **前置依赖** | T1 |
| **后置依赖** | T3、T11、T15 |
| **验收标准** | 跑建表脚本后 `data/jarvis.db` 生成，用 DB Browser 能看到10张表；settings 表有 1 行默认值；重复启动不会重复建表 |
| **优先级** | 🔴 P0 |

---

### 🔧 T3: 认证 & 设置 (Settings API)

| 维度 | 内容 |
|------|------|
| **输入契约** | T1、T2 完成 |
| **交付物** | `app/api/settings/*` + `app/api/auth/*` + `app/settings/` 设置页 |
| **输出契约** | 1. `GET /api/settings` 返回 §6.5 Settings 类型，API Key 返回掩码 `****` 不回明文<br>2. `PUT /api/settings` 部分更新（没传的字段不变），写 settings 表<br>3. `POST /api/auth/login`：密码登录（bcrypt hash 比对），未开密码保护时跳过<br>4. 设置页 UI：分「通用 / LLM / 日历 / 语音-JARVIS / 语音-FRIDAY / 图像生成」6 卡片；语音部分有「试听」按钮；每个 Key 输入框旁边有 LINKED/OFFLINE 红绿指示灯 |
| **实现约束** | - 保存 API Key 时前端会校验 Key 格式（`sk-...` 等）<br>- NextAuth session 配置本地 JWT，不用数据库 session |
| **前置依赖** | T1、T2 |
| **后置依赖** | T6、T11、T14 |
| **验收标准** | 设置页填了 Key 保存后，刷新仍在；Key 显示 `sk-***********xxxx`；指示灯正确；开启密码后刷新需重登录 |
| **优先级** | 🔴 P0 |

---

### 🔧 T4: 主题系统 & HUD 外壳

| 维度 | 内容 |
|------|------|
| **输入契约** | T1 完成，tailwind.config.ts 已存在 |
| **交付物** | `components/theme/*` + Tailwind 主题配置 |
| **输出契约** | 1. Tailwind `darkHud` 与 `lightClean` 两套主题色板（JARVIS蓝/FRIDAY紫联动 personality）<br>2. `HudShell.tsx`：4角 L 形切角装饰 + 扫描线背景 + 右上角 `JARVIS ONLINE` 状态标签（Orbitron字体）<br>3. `ThemeProvider.tsx`：Zustand 存储当前主题 + 当前人格（人格变化自动切主题主色）<br>4. `ThemeToggle.tsx`：右上角切换按钮 + 主题+人格联动 |
| **实现约束** | - Orbitron + Inter + JetBrains Mono 字体通过 `next/font/google` 预加载，不阻塞首屏<br>- 浅色主题不叠加扫描线和发光效果 |
| **前置依赖** | T1 |
| **后置依赖** | T5、T19 |
| **验收标准** | 两种主题切换无样式错位；右上角状态标签颜色随人格切换；字体显示正确；4角装饰在所有页面存在 |
| **优先级** | 🔴 P0 |

---

### 🔧 T5: 聊天界面 (UI 框架)

| 维度 | 内容 |
|------|------|
| **输入契约** | T4 已完成（HUD外壳可用） |
| **交付物** | `components/chat/*` + `app/page.tsx` 聊天页 |
| **输出契约** | 1. 左栏：会话列表（新建/删除/切换/置顶/重命名）<br>2. 右栏：消息气泡流式滚动 + 底栏 Composer<br>3. `Composer.tsx`：多行输入框 + 🗣️麦克风占位按钮 + ➕上传文件/图片占位按钮<br>4. `MessageBubble.tsx`：用户消息（右对齐，带头像=钢铁侠头盔剪影）/ AI消息（左对齐，带人格色边框），操作按钮位置先占位 |
| **实现约束** | - 消息历史虚拟滚动（react-window），支持 500+ 条流畅<br>- Composer 支持 Shift+Enter 换行，Enter 发送 |
| **前置依赖** | T4 |
| **后置依赖** | T6、T12、T13 |
| **验收标准** | 新建/切换会话 UI 正确；左右栏比例合理；输入框能打字；长消息自动滚动；会话列表持久化 |
| **优先级** | 🔴 P0 |

---

### 🔧 T6: 聊天 API + LLM 接入 + 双人格

| 维度 | 内容 |
|------|------|
| **输入契约** | T3 (Settings)、T5 (UI) 完成 |
| **交付物** | `lib/ai/*` + `app/api/chat/route.ts` |
| **输出契约** | 1. `client.ts`：根据 Settings 当前选的 Provider 返回对应 Vercel AI SDK 实例<br>2. `personalities/jarvis.ts` + `friday.ts`：System Prompt（对齐 ALIGNMENT §5.1 的称呼+语气+口头禅）<br>3. `tool-registry.ts`：工具注册骨架，先注册空的 mock 占位工具<br>4. `chat-stream.ts`：主循环（LLM→工具返回→再LLM→输出），按 §6.1 SSE 事件格式输出<br>5. `POST /api/chat`：返回 SSE 流 |
| **实现约束** | - 没填 LLM Key 时返回 403 + 弹窗指引跳设置页<br>- AI SDK streamingTextResponse 封装 |
| **前置依赖** | T3、T5 |
| **后置依赖** | T7、T8、T9、T10、T13、T14、T15 |
| **验收标准** | 问"你是谁"：JARVIS时答管家风格+叫先生，FRIDAY答干练风格+叫老板；连续对话3轮记忆正确；SSE在网络面板能看到 text-delta 事件 |
| **优先级** | 🔴 P0 |

---

### 🔧 T7: 记忆模块 (短期上下文 + 长期记忆)

| 维度 | 内容 |
|------|------|
| **输入契约** | T2、T6 完成 |
| **交付物** | `lib/memory/*` |
| **输出契约** | 1. 短期上下文：自动截取最近 30 轮消息（超出部分截断），附带 System Prompt<br>2. 长期记忆抽取：每轮对话结束后，用 LLM 判别是否有值得记住的事实（生日/过敏/喜欢的称呼/职业/常用网站等）<br>3. 记忆注入：对话开头把 long_term_memory 表中 importance ≥ 3 的记录按类型分组拼入 Prompt<br>4. last_accessed_at 每次命中更新 |
| **实现约束** | - 记忆抽取失败不影响主流程（吞错+记录日志）<br>- 每条记忆 ≤ 200 字，防止 Prompt 爆炸 |
| **前置依赖** | T2、T6 |
| **后置依赖** | 无 |
| **验收标准** | 对话中说"我姓王，叫我王先生" → 下一轮对话 JARVIS 称呼"王先生"；重启 JARVIS 后仍记得；long_term_memory 表中有新行 |
| **优先级** | 🟠 P1 |

---

### 🔧 T8: 消息增强 (置信度 + 操作按钮)

| 维度 | 内容 |
|------|------|
| **输入契约** | T5、T6 完成 |
| **交付物** | 改造 `MessageBubble.tsx` + `lib/ai/confidence.ts` |
| **输出契约** | 1. 🔊朗读（占位，T12接入）+ 🔁重生成（重新调 /api/chat 不带最后AI消息）+ 📋复制（Copy to Clipboard）+ ➕记住这段（手动加长期记忆）4 个按钮<br>2. AI 消息左下角置信度能量条：`confidence.ts` 基于 LLM 返回的 `reasoning_effort` + 工具引用情况打分（0~100），<30 自动附加"⚠️该回答为推测，建议验证"<br>3. SSE 新增 `confidence` 事件，前端接收后填充能量条 |
| **实现约束** | - 能量条用 Tailwind 渐变，不用额外图表库 |
| **前置依赖** | T5、T6 |
| **后置依赖** | T12（🔊按钮接真实语音） |
| **验收标准** | 4 按钮都能点击；重生成功能真的换了回答；复制正常；置信度条显示颜色正确（低=红/中=黄/高=青） |
| **优先级** | 🟠 P1 |

---

### 🔧 T9: Web 搜索工具

| 维度 | 内容 |
|------|------|
| **输入契约** | T6 tool-registry 已就绪 |
| **交付物** | `lib/tools/search.ts` + `app/api/tools/search/route.ts` |
| **输出契约** | 1. 搜索 Provider：Brave Search API（免费 Key 每日额度够个人用）<br>2. 工具名称 `search_web`，工具描述对齐 §2 F7，函数签名匹配 AI SDK tool() 格式<br>3. 结果格式：最多 8 条，含 title/url/snippet，加引用序号 [1][2] 让 LLM 引用<br>4. 未配 Key 时降级：走 DuckDuckGo 公开 HTML 抓取（无需 Key，稍慢但能用） |
| **实现约束** | - 超时 10 秒；DuckDuckGo 抓取失败优雅降级<br>- 搜索结果自动去重 |
| **前置依赖** | T6 |
| **后置依赖** | T15（工作流步骤中能调用搜索） |
| **验收标准** | 说"今天有什么新闻" → AI 回答中带来源链接；点开链接是真实新闻；搜索 API 能单独用 Postman 测通 |
| **优先级** | 🟠 P1 |

---

### 🔧 T10: 文件读取工具

| 维度 | 内容 |
|------|------|
| **输入契约** | T6 tool-registry 已就绪，T5 Composer 上传占位按钮 |
| **交付物** | `lib/tools/file.ts` + `app/api/tools/file/read/route.ts` + 改造 Composer 上传区 |
| **输出契约** | 1. 支持格式：`.txt` / `.md` / `.csv` / `.json` / `.docx`（纯文本提取）/ `.pdf`（纯文本提取）<br>2. 工具：`read_file(file_name)` 给 LLM 引用<br>3. 前端：拖放 + 点击上传，文件存在 `data/attachments/<session_id>/`，message_attachments 表记一行 |
| **实现约束** | - 单文件 ≤ 20MB；文本 > 10000 字符先 AI 摘要再给 LLM<br>- 附件有白名单后缀过滤（防止传 exe） |
| **前置依赖** | T6、T5 |
| **后置依赖** | T15（工作流步骤） |
| **验收标准** | 上传一个 `.txt` 并问"帮我总结这个文件" → AI 正确回答内容；message_attachments 表新增记录 |
| **优先级** | 🟠 P1 |

---

### 🔧 T11: 日历集成 (本地 + 飞书 + Google)

| 维度 | 内容 |
|------|------|
| **输入契约** | T2、T3 完成（Settings 有飞书/Google Key 配置项） |
| **交付物** | `lib/tools/calendar.ts` + `app/calendar/page.tsx` 日历页 + 工具注册 |
| **输出契约** | 1. 日历页：月视图（shadcn日历组件），新增/编辑/删除弹窗，增删改落到 calendar_events_local 表<br>2. 飞书日历：`getEvents()` + `createEvent()`，用户 Settings 填 AppId/Secret；OAuth 授权流程<br>3. Google Calendar：同源，复用飞书结构<br>4. 合并视图：`source=all` 时把本地/飞书/Google 合并显示，color 对应不同来源色块<br>5. 工具 `get_calendar_events`、`create_calendar_event`，LLM 可调用 |
| **实现约束** | - 飞书/Google token 加密存储（AES，Key 派生自设置密码或默认硬编码弱Key仅个人用）<br>- 网络失败只返回本地日历，不报致命错误 |
| **前置依赖** | T2、T3 |
| **后置依赖** | T15（工作流步骤） |
| **验收标准** | 本地增删改正确；飞书授权后能拉到飞书日程；合并视图三色正确；说"帮我明天下午3点加个和老板的会" → 工具真的创建了日程 |
| **优先级** | 🟠 P1 |

---

### 🔧 T12: 语音输入输出 (双音色预设)

| 维度 | 内容 |
|------|------|
| **输入契约** | T5、T8 完成（Composer 麦克风按钮占位 + AI消息🔊按钮占位） |
| **交付物** | `components/voice/*` + 改造 Composer + MessageBubble 🔊按钮 |
| **输出契约** | 1. **语音输入**：`MicButton.tsx` 用 Web Speech API (`SpeechRecognition`)；zh-CN + en-US 自动识别语言；长按 Ctrl+Space 录音；录音中脉冲动画（CSS keyframes）<br>2. **语音输出**：`PlaybackBar.tsx` 用 Web Speech API (`speechSynthesis`)；逐词高亮（onboundary 事件）；朗读中右上角状态转 `JARVIS SPEAKING / FRIDAY SPEAKING`<br>3. **双音色预设**：JARVIS 默认 voice=David/Huihui + rate=0.9 + pitch=0.8；FRIDAY 用 Zira/Xiaoyi + rate=1.05 + pitch=1.1；Settings 中用户可覆盖<br>4. 设置页「自动朗读新消息」开关生效 |
| **实现约束** | - 浏览器不支持 Web Speech（如 Firefox）时隐藏按钮 + 提示"请用 Chrome/Edge"<br>- 启动时朗读"系统初始化完成，先生/老板"（可设置关闭） |
| **前置依赖** | T5、T8 |
| **后置依赖** | T15（工作流 notify 步骤）、T19（启动朗读） |
| **验收标准** | 按住 Ctrl+Space 说"你好"，输入框出现字；AI消息点🔊能听到声音，男声/女声对应人格切换正确；设置页试听按钮正常；语速/音调调节生效 |
| **优先级** | 🟠 P1 |

---

### 🔧 T13: 图像识别 (AI看图)

| 维度 | 内容 |
|------|------|
| **输入契约** | T5、T6 完成 |
| **交付物** | 改造 Composer 图片上传 + `components/image/ImageUploader.tsx` + MessageBubble 图片展示 + T6 多模态消息拼接 |
| **输出契约** | 1. `ImageUploader.tsx`：点击/粘贴/拖放上传，多张，支持 jpg/png/webp，前端自动压缩 ≤ 10MB（Canvas API）<br>2. 图片转 base64 data URL 存在 `messages.images_json` 字段；聊天中显示缩略图（可点击放大用 `ImageViewer.tsx`）<br>3. 发给 LLM：按 OpenAI 多模态格式 `[{type:"image_url", image_url:{url: base64}}]` 拼到 messages 数组中 |
| **实现约束** | - `content-type` 白名单；文件名安全（strip 路径）<br>- 图 > 2K 分辨率自动 resize 到 2K，降低 token 消耗 |
| **前置依赖** | T5、T6 |
| **后置依赖** | 无 |
| **验收标准** | 上传一张写有"Hello JARVIS"的截图，问"图里写了什么" → AI回答"Hello JARVIS"；图在 MessageBubble 里正确显示，点击能放大 |
| **优先级** | 🟠 P1 |

---

### 🔧 T14: 图像生成 (DALL-E 3 + 成本确认)

| 维度 | 内容 |
|------|------|
| **输入契约** | T3、T6 完成 |
| **交付物** | `lib/image/generate.ts` + `app/api/image/generate/route.ts` + 成本确认 HUD Dialog |
| **输出契约** | 1. 工具注册：`generate_image(prompt, size, style, count)`，AI 调工具前先走「成本确认」<br>2. 成本算法：`count * (size==1024? 0.04 : size==1792? 0.08)` USD，换算成人民币显示<br>3. 确认 Dialog：HUD警告框样式，`AFFIRMATIVE`/`NEGATIVE` 按钮<br>4. 生成完成后图片显示在 AI Message 中，附带下载按钮（save link as）；同时服务端复制副本到 `public/temp_gen/` 存 30 天 |
| **实现约束** | - Settings 关闭「成本确认」时不弹窗（用户知道在花钱）<br>- DALL-E 失败（不合规提示词）给出友好错误"提示词不符合内容政策，换个说法试试" |
| **前置依赖** | T3、T6 |
| **后置依赖** | T15（工作流中可画图） |
| **验收标准** | 说"画一只猫坐在月球" → 弹成本提示 → 确认后约 20 秒出现图片；下载按钮能存到本地；settings关确认后不再弹 |
| **优先级** | 🟠 P1 |

---

### 🔧 T15: 工作流引擎 Core (状态机 + 步骤注册表)

| 维度 | 内容 |
|------|------|
| **输入契约** | T2、T6、T9、T10、T11、T12、T14 完成（所有工具和 AI 调用就绪） |
| **交付物** | `lib/workflow/{types, engine, step-registry, steps/*, templates}` |
| **输出契约** | 1. `types.ts`：Workflow / Node / Edge / Run / StepLog + 变量语法 `{{ step_xxx.output.yyy }}`<br>2. `step-registry.ts`：注册 6 种步骤 → `ai_step / tool_step(搜索/文件/日历/画图) / notify_step(浏览器通知+语音朗读) / condition_step(if/else) / delay_step`<br>3. `engine.ts`：BFS/拓扑排序执行节点；串行默认；条件分支走 true 边；失败重试最多 3 次（指数退避 2s→4s→8s）；循环最多 20 次防死循环<br>4. 所有步骤落 workflow_step_logs 表 + run 表实时更新 status |
| **实现约束** | - 任何步骤 throw 不中断其他并行步骤；最后汇总失败<br>- 变量语法解析用正则 `\{\{\s*(\w+)\.(\w+)(?:\.(\w+))?\s*\}\}` 递归替换 |
| **前置依赖** | T2、T6、T9、T10、T11、T12、T14 |
| **后置依赖** | T16、T17、T18 |
| **验收标准** | 手动构造「搜索→AI总结→朗读」3步 workflow JSON，engine.run() 全部成功，日志表3条 success；condition 分支走 true 正常 |
| **优先级** | 🔴 P0 |

---

### 🔧 T16: 调度器 node-cron + Webhook 端点

| 维度 | 内容 |
|------|------|
| **输入契约** | T15 完成 |
| **交付物** | `lib/workflow/scheduler.ts` + `app/api/workflow/webhook/[id]/route.ts` |
| **输出契约** | 1. `scheduler.ts`：Next.js 启动时（singleton）从 workflows 表 where enabled=true AND trigger_type=cron 加载 → 为每条调 `cron.schedule(expr, fn, { timezone })`；enabled 切换实时启停；Server重启自动恢复所有任务<br>2. Webhook：`POST /api/workflow/webhook/:hookId`，从 workflows 表找 trigger_config.webhookSecret 匹配的 → 触发运行；body 注入 `webhook.body.*` 变量；日志记录 trigger_source=调用者IP<br>3. Settings 可配置全局并发上限（默认 ≤ 5 个 workflow 同时跑） |
| **实现约束** | - Cron 表达式用 6 段格式（含秒）；给用户预设模板（"每天8点"="0 0 8 * * *"）<br>- Webhook 验签：Headers 支持 `X-JARVIS-Signature` HMAC SHA256，可选开关 |
| **前置依赖** | T15 |
| **后置依赖** | 无 |
| **验收标准** | 新建一个 cron="* * * * *"（每分钟）的测试工作流 → 1 分钟内运行日志出现 1 条 success；Webhook 用 curl 测能触发 |
| **优先级** | 🔴 P0 |

---

### 🔧 T17: 可视化编辑器 (React Flow + 5 模板)

| 维度 | 内容 |
|------|------|
| **输入契约** | T15 完成；React Flow 已安装 |
| **交付物** | `components/workflow/*` + `app/automation/workflow/[id]/edit/page.tsx` |
| **输出契约** | 1. 3 栏布局：左 BlockPalette（触发器/AI/工具/通知/控制流 分类）→ 中 FlowEditor（React Flow 画布）→ 右 PropertyPanel（选中节点参数表单）<br>2. 每个节点有输入/输出 Handle，拖拽连线；条件节点双输出（True/False）<br>3. 工具栏：▶️测试运行 / 💾保存 / ➕新建 / 🗑️删除 / 📋复制 / ↩️↪️撤销重做（xzustand+immer）<br>4. 「模板选择器」弹窗：5 官方模板缩略图卡片，点「导入」自动生成节点连线<br>5. 变量语法提示：PropertyPanel 输入框旁有 📋 变量选择器，列出所有前面节点可输出的字段 |
| **实现约束** | - React Flow 用 React Flow "Controls + MiniMap + Background" 组件<br>- 保存前校验：必须有至少 1 个 Trigger 节点 + 没有孤立节点，否则提示红色HUD警告 |
| **前置依赖** | T15 |
| **后置依赖** | T18 |
| **验收标准** | 导入「每日晨报」模板 → 节点正确，测试运行成功；拖拽从 Palette 拖一个「发送通知」节点到画布并连线 → 保存无校验错误 |
| **优先级** | 🔴 P0 |

---

### 🔧 T18: 工作流列表与执行日志

| 维度 | 内容 |
|------|------|
| **输入契约** | T15、T17 完成 |
| **交付物** | `components/workflow/WorkflowList.tsx` + `RunLogViewer.tsx` + `app/automation/page.tsx` |
| **输出契约** | 1. 「自动化」首页：工作流卡片列表，每张显示 name / 下次运行时间 / 最近状态指示灯 / 开关按钮 / 3操作(▶立即运行 / ✏️编辑 / 📋日志)<br>2. 日志详情页：顶部 Run 概览（时间/触发方式/耗时/状态/变量）+ 时间线 StepLog 列表，每步有输入/输出可展开折叠 + 失败错误标红 + 「本步骤重跑」按钮<br>3. 搜索框：按名称/状态/时间范围筛选 Run |
| **实现约束** | - 运行中的 workflow 有进度条实时刷新（SSE 订阅 `/api/workflow/:id/runs/:runId/stream`） |
| **前置依赖** | T15、T17 |
| **后置依赖** | 无 |
| **验收标准** | 创建2个工作流 → 列表显示2卡；切开关工作流暂停了不触发；运行后点日志能看到每一步输入输出；失败的点「重跑」能重新执行 |
| **优先级** | 🟠 P1 |

---

### 🔧 T19: HUD 细节打磨 (启动/扫描/快捷芯片/频道切换)

| 维度 | 内容 |
|------|------|
| **输入契约** | T4、T12、T14、T6 完成 |
| **交付物** | `components/theme/HudLoading.tsx` + 改造聊天页 + MessageBubble 扫描效果 + 快捷芯片 + 频道切换 |
| **输出契约** | 1. 启动：首次加载走 `HudLoading` 组件（圆形扫描环 0→100% + 粒子战甲分析圈 + T12 语音播报初始化完成）<br>2. 快捷命令芯片：Composer 上方 5 胶囊：🗣️语音 / 🖼️图片 / ⚙️切人格 / 🎨画图 / 📅日程 → 每个点击对应打开功能弹窗或传预设Prompt<br>3. AI 消息 `StreamText` 逐字扫描效果：CSS `mask-image` 从左到右 0→100%，伴随轻微背景扫光<br>4. AI 思考中 Loading 用战甲分析圈（SVG 三圆环反方向转 + 粒子点）<br>5. 会话切换：聊天区做频道切换（blur 8px→0 + 1px水平扫描条）<br>6. 按钮悬停脉冲光晕：通用 Button 组件 CSS |
| **实现约束** | - 所有动效用纯 CSS/SVG keyframes，不依赖 gsap / framer-motion（减小包体积）<br>- prefers-reduced-motion 用户自动禁用所有动画 |
| **前置依赖** | T4、T12、T14、T6 |
| **后置依赖** | T20 |
| **验收标准** | 首访有启动动画；切会话有频道切换动画；AI 消息逐字扫描显示；Loading 是战甲圈不是菊花；快速点击按钮有光晕 |
| **优先级** | 🟠 P1 |

---

### 🔧 T20: 全量验收与交付文档

| 维度 | 内容 |
|------|------|
| **输入契约** | 所有 T1~T19 完成 |
| **交付物** | 1. 「全量验收测试报告」—— 按 CONSENSUS §6.1~6.4 逐项跑一遍，全部打 [x]<br>2. 完善 `README.md` 到可用程度（中文图文：装Node→装pnpm→首次启动→填Key→每个功能截图教程→常见问题FAQ）<br>3. 修复验收中发现的所有 Bug<br>4. `data/backups/` 目录 + `.gitignore` 正确排除<br>5. 两个 `.bat` 脚本在真的Windows环境双击试跑一遍 |
| **输出契约** | CONSENSUS §6.1~6.4 所有勾选框 ≥ 95% 通过；剩余 5% 标注为"已知小问题"并给出修复时间 |
| **实现约束** | - 必须在**未配置任何开发环境的新Windows**（用户电脑就是这个环境）试跑一遍才能交付 |
| **前置依赖** | T18、T19 |
| **后置依赖** | 无（MVP交付） |
| **验收标准** | 用新电脑从 0 开始走 README：30 分钟内能跑起来 + 完成 §6 全部验收步骤通过 |
| **优先级** | 🔴 P0 |

---

## 2. 任务执行顺序建议（实际做的时候的 Roadmap）

```
Week 1: Layer 0 + Layer 1 完成 MVP 雏形 (能聊天了!)
  ├─ Day 1: T1 + T2
  ├─ Day 2: T3 + T4
  └─ Day 3-4: T5 + T6
  └─ Day 5: T7 + T8 + Bug Fix  → 周末能测"打字聊天+双人格+置信度+重生成"

Week 2: Layer 2 + Layer 3 多模态 & 工具全部就绪
  ├─ Day 6: T9 + T10 + T11 (三路并行, 工具三连)
  └─ Day 7-8: T12 + T13 + T14 (三路并行, 语音+图像三连)
  └─ Day 9-10: 联调 + 修 Bug → 周末能测完 F1~F17 所有功能

Week 3: Layer 4 自动化 + Layer 5 交付
  ├─ Day 11: T15 (引擎 Core)
  ├─ Day 12: T16 (调度器 + Webhook)
  ├─ Day 13: T17 (可视化编辑器 + 5 模板)
  ├─ Day 14: T18 (列表+日志)
  ├─ Day 15: T19 (HUD 细节打磨)
  └─ Day 16-17: T20 (全量验收 + README + 修 Bug)
  └─ Day 18: ✅ MVP 正式交付 + 开 Phase 2 立项 (手势互动!)
```

> 以上预估按 1 名 AI 编程助手 8 小时/天 算，实际可根据并行度压缩时间（T9/T10/T11 和 T12/T13/T14 可并行）。

---

## 3. 质量门控

### 3.1 拆分完整性
- [x] 所有 CONSENSUS 的 F1~F20 功能至少被 1 个任务覆盖（对照 §12 速查表 → 20/20 ✅）
- [x] 没有任务范围过大（单任务编码 ≤ 1 天为最优，最长任务 T19 = 2 天，可接受）

### 3.2 依赖合理性
- [x] 无循环依赖（§0 Mermaid 依赖图拓扑排序可完全执行）
- [x] 最底层 T1 无依赖；最顶层 T20 无前置外漏依赖

### 3.3 可验证性
- [x] 每个 T 都有明确的「验收标准」，均可手动验证
- [x] 每个 T 的输出契约都有具体文件/接口，可 `ls` 或 用 Postman 查看

### 3.4 依赖速查清单（Approver 必过）
- [ ] T1 → T2/T3/T4 依赖正确
- [ ] T6 依赖 T3(Settings)/T5(UI) 都正确
- [ ] T15 依赖了所有 6 类步骤的底层实现（T9/T10/T11/T12/T14 + T6 AI）
- [ ] T20 是最后一个任务，依赖链完整
