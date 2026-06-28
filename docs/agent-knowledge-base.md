# Agent 核心知识梳理

> 面向「从 0 到 1 做 Agent 产品」的系统笔记。先建立共同语言，再谈具体产品。

---

## 一、Agent 是什么？

### 1.1 一句话定义

**Agent = 以大模型为「大脑」，能感知环境、做规划、调用工具、多步执行，直到完成目标的自主系统。**

和传统 Chatbot 的区别：

| 维度 | Chatbot（对话） | Agent（智能体） |
|------|----------------|-----------------|
| 交互模式 | 一问一答 | 目标驱动，可多轮自主行动 |
| 能力边界 | 主要生成文本 | 可调 API、读文件、写代码、查数据库 |
| 状态 | 会话上下文 | 会话 + 记忆 + 任务状态 |
| 失败处理 | 用户重问 | 可自我纠错、换策略重试 |
| 典型产品 | 客服问答、写作助手 | Cursor、Devin、Manus、Coze 工作流 |

### 1.2 不要混淆的概念

- **Workflow（工作流）**：步骤固定或由人编排，LLM 只是其中一环。适合流程稳定的场景。
- **RAG（检索增强）**：给模型「查资料」的能力，本身不是 Agent，常作为 Agent 的一个工具。
- **Copilot（副驾驶）**：人在环内，AI 辅助决策。Agent 更强调「委派任务、自主完成」。
- **Multi-Agent（多智能体）**：多个 Agent 分工协作，适合复杂任务，但工程成本和调试难度显著上升。

---

## 二、Agent 的核心架构

可以把 Agent 拆成 **5 层**：

```
┌─────────────────────────────────────────┐
│  用户界面（Web / 微信 / API / IDE 插件）   │
├─────────────────────────────────────────┤
│  编排层（Orchestrator）                   │
│  · 任务分解 · 路由 · 多 Agent 调度        │
├─────────────────────────────────────────┤
│  Agent 运行时（Runtime Loop）             │
│  · 推理 → 选工具 → 执行 → 观察 → 再推理   │
├─────────────────────────────────────────┤
│  能力层                                   │
│  · Tools  · MCP  · RAG  · Memory  · Skills│
├─────────────────────────────────────────┤
│  模型层（LLM / VLM / Embedding）          │
└─────────────────────────────────────────┘
```

### 2.1 Agent Loop（最核心）

几乎所有 Agent 产品底层都是这个循环：

```
用户目标
   ↓
[System Prompt + 历史消息 + 工具列表] → LLM 推理
   ↓
输出：纯文本回答  OR  工具调用（tool_use）
   ↓
若调用工具 → 执行 → 把结果塞回上下文 → 继续循环
   ↓
直到：任务完成 / 达到最大步数 / 用户中断
```

典型实现参考（概念层）：

```text
loop:
  response = llm.chat(messages, tools)
  if response.has_tool_calls:
    for call in response.tool_calls:
      result = execute_tool(call.name, call.args)
      messages.append(tool_result(result))
  else:
    return response.text  # 结束本轮
```

**关键参数**：

- `max_iterations`：防止无限循环（通常 10～50）
- `timeout`：单步或整轮超时
- `permission_policy`：哪些工具需用户确认（删文件、发邮件、付款）

### 2.2 System Prompt（灵魂）

System Prompt 决定 Agent 的：

- 角色与人格（「你是 XX 领域助手」）
- 行为边界（「不要编造数据，查不到就说不知道」）
- 工具使用规范（「改代码前先 Read 文件」）
- 输出格式（JSON / Markdown / 结构化报告）

**产品化要点**：Prompt 不是写一次就完，要版本管理、A/B 测试、按场景拆分（如「探索模式」vs「执行模式」）。

### 2.3 Tools（工具）

工具是 Agent 的「手」。常见类型：

| 类型 | 例子 | 说明 |
|------|------|------|
| 内置工具 | Read / Write / Shell / Grep | IDE 类 Agent 标配 |
| HTTP/API | 查天气、调支付、发企微 | 需鉴权与限流 |
| 数据库 | SQL 查询、向量检索 | RAG 常在此 |
| 代码执行 | Python sandbox、浏览器 | 高风险，需沙箱 |
| 人机协作 | AskUser、ConfirmAction | 关键操作前让人确认 |

**工具设计原则**：

1. **粒度适中**：太细 LLM 调用次数爆炸；太粗 LLM 难以控制
2. **描述清晰**：工具名 + 参数说明 = LLM 的 API 文档
3. **幂等与可观测**：同一调用可重试；每步有日志/trace

### 2.4 MCP（Model Context Protocol）

MCP 是 Anthropic 推动的**工具/上下文标准化协议**，让 Agent 以统一方式连接：

- 外部 API（Slack、GitHub、数据库）
- 本地资源（文件系统、浏览器）
- 企业内部系统

**对产品的意义**：不用为每个集成写一套适配器，接入 MCP Server 即可扩展能力。Cursor、Claude Desktop 等已广泛支持。

### 2.5 Memory（记忆）

| 类型 | 时长 | 用途 |
|------|------|------|
| 短期（上下文窗口） | 当前会话 | 多轮对话、工具结果 |
| 会话摘要（Compaction） | 跨轮压缩 | 上下文太长时自动摘要旧消息 |
| 长期记忆 | 跨会话 | 用户偏好、历史任务、知识库 |
| 工作记忆 | 任务级 | 当前 TODO、中间结果 |

**产品陷阱**：一上来就做「万能长期记忆」很难做好；MVP 通常只做会话内上下文 + 可选 RAG。

### 2.6 Skills / Rules

- **Skills**：可复用的任务说明书（「如何写 PR」「如何跑测试」），按需加载，节省 token
- **Rules**：持久行为约束（代码风格、安全策略）

Cursor 的 Skills/Rules 是成熟范例：把领域知识从 Prompt 里拆出来，便于维护和分发。

---

## 三、主流 Agent 模式

### 3.1 ReAct（Reason + Act）

最经典：**思考 → 行动 → 观察 → 再思考**。

适合：开放式任务、需要多步推理的场景。

### 3.2 Plan-and-Execute（先规划再执行）

1. Planner 生成步骤列表
2. Executor 逐步执行
3. 必要时 Re-plan

适合：步骤清晰的长任务（写报告、做调研、批量数据处理）。

### 3.3 Router / 多 Agent 分工

- **Router**：根据用户意图路由到专用 Agent（代码 Agent / 写作 Agent / 数据分析 Agent）
- **Supervisor + Workers**：主管分配子任务给子 Agent，汇总结果

适合：能力域差异大、单一 Prompt 搞不定的产品。

**建议**：0→1 阶段先用**单 Agent + 好工具**；多 Agent 是优化手段，不是起点。

### 3.4 Human-in-the-Loop（人在环内）

关键节点暂停等人确认：

- 花钱、删数据、对外发送
- 不确定时的澄清问题

**微信/ToC 产品尤其需要**：用户信任 > 全自动。

---

## 四、技术栈怎么选（2026 视角）

### 4.1 分层选型

| 层 | 常见选择 | 备注 |
|----|----------|------|
| 模型 | GPT-4o、Claude、Gemini、DeepSeek、Qwen | 按成本/中文/工具调用能力选 |
| Agent 框架 | LangGraph、AutoGen、CrewAI、自研 Loop | 复杂编排选 LangGraph；简单可自研 |
| RAG | LlamaIndex、自研向量库 + Embedding | 文档问答类必备 |
| 向量库 | pgvector、Milvus、Qdrant、Chroma | 小规模 pgvector 够用 |
| 可观测 | Langfuse、LangSmith、OpenTelemetry | 上线前就要有 trace |
| 部署 | Vercel / 云函数 / K8s / 本地 | ToB 常私有化 |

### 4.2 自研 vs 框架

| 路径 | 优点 | 缺点 |
|------|------|------|
| 框架（LangGraph 等） | 快、社区方案多 | 抽象重、定制深时反而绕 |
| 自研 Loop（100～300 行） | 完全可控、易调试 | 编排、多 Agent 要自己造 |
| 平台（Coze、Dify、扣子） | 零代码、快速验证 | 定制和私有化受限 |

**0→1 建议**：用**最薄的一层**跑通「用户输入 → Agent 完成一件事 → 可观测」；别一开始堆框架。

### 4.3 Cursor SDK 参考（若做开发者向 Agent）

Cursor 提供 `@cursor/sdk` / `cursor-sdk`，核心模型：

- `Agent.prompt()`：一次性任务
- `Agent.create()` + `agent.send()`：多轮、流式、可取消
- Local vs Cloud runtime

适合：CI 里跑代码审查、自动化脚本、把 Cursor Agent 嵌进自己的产品。

---

## 五、做 Agent 产品：从 0 到 1 的路径

### 5.1 先回答 5 个问题

1. **谁的用户？**（开发者 / 运营 / 经销商 / 普通消费者）
2. **什么任务？**（必须具体：「帮写公众号」不够，「根据产业链数据生成可发布的微信稿」更好）
3. **成功标准？**（完成率、耗时、用户是否愿意付费）
4. **Agent 必要吗？**（固定 workflow 能否解决 80%？）
5. **数据从哪来？**（私有知识库、API、用户上传）

### 5.2 MVP 应该长什么样

**只做一件事，做到可演示、可度量：**

```
MVP = 一个界面 + 一个 Agent + 2～5 个工具 + 基础日志
```

避免 MVP 包含：

- 多 Agent 编排
- 复杂长期记忆
- 10+ 工具
- 完美 UI

### 5.3 推荐迭代顺序

```
Phase 0  单轮 Prompt（验证任务是否成立）
Phase 1  Agent Loop + 1～3 工具（验证能否自动完成）
Phase 2  RAG / 外部 API（注入领域知识）
Phase 3  权限、确认、错误恢复（可上线）
Phase 4  记忆、多 Agent、性能优化（规模化）
Phase 5  评估体系 + 持续微调 Prompt/工具（产品化）
```

### 5.4 评估与质量（很多人跳过，但产品必做）

| 指标 | 含义 |
|------|------|
| 任务完成率 | 用户目标是否真正达成 |
| 步数 / 耗时 / Token 成本 | 效率与商业模型 |
| 工具调用准确率 | 是否调对工具、参数对不对 |
| 幻觉率 | 尤其有数据输出的场景 |
| 用户中断率 | 是否经常需要人工接管 |

**方法**：准备 20～50 条真实用户任务作为 golden set，每次改 Prompt/工具都跑一遍回归。

### 5.5 安全与合规

- **工具沙箱**：Shell、代码执行必须隔离
- **敏感操作确认**：支付、发布、删改
- **Prompt 注入防护**：用户输入不要覆盖 system 指令
- **数据边界**：Agent 能访问哪些文件/API
- **微信/公众号场景**：内容合规、AI 生成标识

---

## 六、常见坑

1. **把 Agent 当 Chatbot 卖**：用户期望「帮我做完」，结果只给建议 → 差评
2. **工具太多**：LLM 选错工具，调试地狱
3. **没有 max_steps**：死循环烧 token
4. **不可观测**：线上出问题无法复现
5. **过早 Multi-Agent**：复杂度指数上升，团队还很小
6. **忽视 latency**：10 步 × 每步 3s = 用户等半分钟
7. **Prompt 堆满业务规则**：应拆成 Skills/RAG/后处理

---

## 七、和你现有项目的关联（待细化）

你已有 `hotIndustryChain`（产业链内容、知识付费、公众号文稿生成）等方向，Agent 产品可能的结合点：

| 方向 | Agent 能做什么 |
|------|----------------|
| 公众号/视频号内容 | 选题 → 调研 → 成稿 → 排版 → 发布 checklist |
| 产业知识付费 | 个性化答疑 Agent、课件生成、经销商话术助手 |
| 量化/策略 | 自然语言描述策略 → 生成/回测代码（高风险，需强约束） |

**具体产品定义等你下一轮聊完再填进 `product-roadmap-template.md`。**

---

## 八、术语速查

| 术语 | 解释 |
|------|------|
| Tool Use / Function Calling | 模型输出结构化工具调用请求 |
| Context Window | 模型一次能看的 token 上限 |
| Compaction | 压缩历史消息以节省上下文 |
| RAG | 检索相关文档再生成答案 |
| MCP | 模型上下文协议，标准化工具接入 |
| Subagent | 主 Agent 派发的子任务 Agent |
| Trace / Span | 一次 Agent 运行的可观测记录 |
| Golden Set | 用于回归测试的标准任务集 |

---

## 九、五大支柱（深入）

Prompt、知识库、评测、技能调用、模型选型（含微调）的专题笔记见：

**[agent-five-pillars.md](./agent-five-pillars.md)**

---

## 十、推荐阅读 / 参考

- [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [LangGraph 文档](https://langchain-ai.github.io/langgraph/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Cursor SDK 文档](https://cursor.com/docs/sdk/typescript)

---

*最后更新：2026-06 · 待产品方向确认后继续补充*
