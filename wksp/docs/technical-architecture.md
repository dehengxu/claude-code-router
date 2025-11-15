# Claude Code Router 技术架构详解

## 一、系统架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                       Claude Code (客户端)                       │
│              (发送 Anthropic Messages API 格式请求)              │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                 HTTP 接口层 (Fastify Server)                    │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  POST /v1/messages                                        │ │
│  │  POST /v1/messages/count_tokens                          │ │
│  │  GET  /api/config                                        │ │
│  │  POST /api/config                                        │ │
│  │  GET  /api/transformers                                  │ │
│  │  GET  /ui/* (静态文件)                                   │ │
│  └───────────────────────────────────────────────────────────┘ │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│              Fastify Hooks (请求处理管道)                        │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  1. preHandler: Authentication (apiKeyAuth)              │ │
│  │     ├─ Bearer Token / x-api-key 验证                     │ │
│  │     └─ 安全限制：无 APIKEY 强制 127.0.0.1                │ │
│  │                                                           │ │
│  │  2. preHandler: Agent 处理                               │ │
│  │     ├─ 遍历所有 Agent.shouldHandle()                     │ │
│  │     ├─ Agent.reqHandler() 预处理                         │ │
│  │     └─ 注入 Agent.tools 到 req.body.tools                │ │
│  │                                                           │ │
│  │  3. preHandler: Router (路由决策)                        │ │
│  │     ├─ Token 计数 (tiktoken)                             │ │
│  │     ├─ 长上下文判断 (>60K tokens)                        │ │
│  │     ├─ 项目特定配置                                      │ │
│  │     ├─ 自定义路由脚本                                    │ │
│  │     └─ 选择目标模型                                      │ │
│  │                                                           │ │
│  │  4. onError: 错误处理                                    │ │
│  │     └─ EventEmitter.emit('onError')                      │ │
│  │                                                           │ │
│  │  5. onSend: 响应处理                                     │ │
│  │     ├─ 缓存用量数据 (sessionUsageCache)                  │ │
│  │     ├─ Agent 工具调用拦截                                │ │
│  │     │  └─ SSEParser → rewriteStream → SSESerializer      │ │
│  │     │     ├─ 检测 content_block_start                    │ │
│  │     │     ├─ 收集工具参数 (input_json_delta)             │ │
│  │     │     ├─ 执行 Agent.handler()                        │ │
│  │     │     ├─ 重写 messages (assistant + tool_result)     │ │
│  │     │     └─ 递归调用 /v1/messages                       │ │
│  │     └─ EventEmitter.emit('onSend')                       │ │
│  └───────────────────────────────────────────────────────────┘ │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│           @musistudio/llms (LLM 适配器层)                        │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  1. 加载配置                                              │ │
│  │     ├─ Providers (API 端点、密钥、模型)                  │ │
│  │     └─ Transformers (请求/响应转换)                      │ │
│  │                                                           │ │
│  │  2. 请求转换                                              │ │
│  │     ├─ 路由选择的目标模型                                │ │
│  │     ├─ 应用 Transformer 链 (全局 + 模型特定)             │ │
│  │     └─ 转换为提供商特定格式                              │ │
│  │                                                           │ │
│  │  3. 发送请求                                              │ │
│  │     ├─ HTTP 请求到提供商 API                             │ │
│  │     ├─ 错误处理 (重试、降级)                            │ │
│  │     └─ 流式/非流式支持                                   │ │
│  │                                                           │ │
│  │  4. 响应转换                                              │ │
│  │     ├─ 转换回 Anthropic 格式                             │ │
│  │     └─ 返回 SSE Stream 或 JSON                           │ │
│  └───────────────────────────────────────────────────────────┘ │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                      LLM 提供商                                  │
│  ┌──────────────────┬──────────────────┬──────────────────┐      │
│  │  OpenRouter      │   DeepSeek       │  Gemini         │      │
│  ├──────────────────┼──────────────────┼──────────────────┤      │
│  │  Ollama (local)  │   火山引擎        │  阿里通义       │      │
│  ├──────────────────┼──────────────────┼──────────────────┤      │
│  │  SiliconFlow     │   ModelScope     │   ...           │      │
│  └──────────────────┴──────────────────┴──────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

## 二、数据流图

### 2.1 完整请求流程

```
┌─────────────┐
│ Claude Code │
└──────┬──────┘
       │ HTTP POST /v1/messages
       v
┌─────────────────────────────────────────────────────────┐
│                    Fastify Server                       │
│  • 监听 127.0.0.1:3456 (无 APIKEY)                     │
└──────┬──────────────────────────────────────────────────┘
       v
┌─────────────────────────────────────────────────────────┐
│              Fastify Hook: preHandler                   │
└──────┬──────────────────────────────────────────────────┘
       │
       ├─▶ 1. Authentication
       │     └─▶ 验证 APIKEY (Bearer / x-api-key)
       │
       ├─▶ 2. Agent Detection
       │     ├─▶ 遍历 AgentsManager.getAllAgents()
       │     ├─▶ 调用 agent.shouldHandle(req, config)
       │     ├─▶ 调用 agent.reqHandler(req, config)
       │     └─▶ 将 agent.tools 注入 req.body.tools
       │
       └─▶ 3. Router Decision
             ├─▶ calculateTokenCount()  # 使用 tiktoken
             │
             ├─▶ getProjectSpecificRouter()
             │   └─▶ 查找 session 和 project 配置
             │
             ├─▶ 优先级判断:
             │     1) 自定义路由脚本 (CUSTOM_ROUTER_PATH)
             │     2) 显式模型指定 (req.body.model)
             │     3) 长上下文检测 (tokenCount > 60K)
             │     4) 子 Agent 模型标签
             │     5) Haiku 后台路由
             │     6) Web 搜索检测
             │     7) 思考模式检测
             │     8) 默认模型 (Router.default)
             │
             └─▶ 设置 req.body.model = "provider,model"

┌─────────────────────────────────────────────────────────┐
│              Fastify Hook: preHandler (cont)            │
└──────┬──────────────────────────────────────────────────┘
       v
┌─────────────────────────────────────────────────────────┐
│            @musistudio/llms (请求适配)                  │
│                                                         │
│  ┌─────────────┐      ┌──────────────┐      ┌──────────┐│
│  │ 原始请求    │ ───▶ │ 转换器链      │ ───▶ │ 目标格式 ││
│  │ (Anthropic)│      │ (Transformers)│      │          ││
│  └─────────────┘      └──────────────┘      └──────────┘│
└──────┬──────────────────────────────────────────────────┘
       v
┌─────────────────────────────────────────────────────────┐
│          LLM Provider API (HTTP 请求)                   │
│  例如: https://openrouter.ai/api/v1/chat/completions    │
└──────┬──────────────────────────────────────────────────┘
       v
┌─────────────────────────────────────────────────────────┐
│            @musistudio/llms (响应适配)                  │
│                                                         │
│  ┌───────────┐      ┌──────────────┐      ┌───────────┐│
│  │ 原始响应  │ ───▶ │ 转换器链      │ ───▶ │ Anthropic ││
│  │           │      │ (Transformers)│      │  格式     ││
│  └───────────┘      └──────────────┘      └───────────┘│
└──────┬──────────────────────────────────────────────────┘
       v
┌─────────────────────────────────────────────────────────┐
│              Fastify Hook: onSend                       │
└──────┬──────────────────────────────────────────────────┘
       │
       ├─▶ 分支 1: 非流式响应
       │     └─▶ sessionUsageCache.put()
       │     └─▶ return JSON
       │
       └─▶ 分支 2: 流式响应 + Agent
             │
             ├─▶ payload.pipeThrough(SSEParserTransform)
             │     └─▶ 解析 SSE 事件
             │
             ├─▶ rewriteStream(eventStream, handler)
             │     │
             │     ├─▶ 检测 content_block_start
             │     ├─▶ 收集 input_json_delta
             │     ├─▶ 检测 content_block_stop
             │     ├─▶ JSON5.parse() 工具参数
             │     ├─▶ 执行 agent.handler()
             │     ├─▶ 构建 assistant + tool_result 消息
             │     ├─▶ 重写 req.body.messages
             │     ├─▶ 递归调用 fetch(/v1/messages)
             │     │   └─▶ 新流经过 SSEParser
             │     │   └─▶ 读取并 enqueue 到 controller
             │     │   └─▶ AbortController 管理取消
             │     └─▶ return data
             │
             └─▶ rewrittenStream.pipeThrough(SSESerializerTransform)
                   └─▶ 序列化为 SSE 格式

┌─────────────────────────────────────────────────────────┐
│              Fastify Hook: onSend (cont)                │
└──────┬──────────────────────────────────────────────────┘
       │
       ├─▶ 克隆流（tee）
       │   ├─▶ 1. 原始流：返回客户端
       │   └─▶ 2. 克隆流：后台读取 usage
       │       └─▶ 丢弃非 message_delta 事件
       │       └─▶ JSON.parse() 提取 usage
       │       └─▶ sessionUsageCache.put()
       │
       └─▶ 返回 Stream → HTTP Response

┌─────────────┐
│ Claude Code │
└─────────────┘
```

### 2.2 路由决策流程

```
┌──────────────────────────────┐
│   req.body 和 config         │
└──────────┬───────────────────┘
           │
           ├─▶ [Token 计数]
           │    calculateTokenCount()
           │    └─▶ messages + system + tools
           │
           ├─▶ [自定义路由脚本]
           │    if (config.CUSTOM_ROUTER_PATH)
           │    └──▶ require() 并调用
           │         └─▶ return "provider,model" or null
           │
           ├─▶ 无自定义结果？
           │    │
           │    ├─▶ [项目特定路由]
           │    │    ├─▶ 读取 sessionId 从 metadata.user_id
           │    │    ├─▶ searchProjectBySession()
           │    │    │   └─▶ 查找 {sessionId}.jsonl
           │    │    ├─▶ 读取 session config
           │    │    ├─▶ 读取 project config
           │    │    └─▶ 使用 Router.*
           │    │
           │    ├─▶ [显式模型指定]
           │    │    if (req.body.model.includes(","))
           │    │    └──▶ 解析为 "provider,model"
           │    │
           │    ├─▶ [长上下文路由]
           │    │    if (tokenCount > 60K || lastUsage > 60K)
           │    │    └──▶ use Router.longContext
           │    │
           │    ├─▶ [子 Agent 模型标签]
           │    │    if (system[1].text.includes("<CCR-SUBAGENT-MODEL>"))
           │    │    └──▶ 解析并移除标签
           │    │
           │    ├─▶ [Haiku 后台路由]
           │    │    if (model.includes("claude") && model.includes("haiku"))
           │    │    └──▶ use Router.background
           │    │
           │    ├─▶ [Web 搜索路由]
           │    │    if (tools includes "web_search")
           │    │    └──▶ use Router.webSearch
           │    │
           │    ├─▶ [思考模式路由]
           │    │    if (thinking.enabled)
           │    │    └──▶ use Router.think
           │    │
           │    └─▶ [默认路由]
           │         └──▶ use Router.default
           │
           └─▶ req.body.model = "provider,model"
```

## 三、流式处理架构详解

### 3.1 SSE（Server-Sent Events）格式

**Anthropic SSE 格式**：
```
event: message_start
data: {"type": "message_start", "message": {...}}

event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {...}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {...}}

event: content_block_stop
data: {"type": "content_block_stop", "index": 0}

event: message_delta
data: {"type": "message_delta", "delta": {...}, "usage": {...}}

event: message_stop
data: {"type": "message_stop"}
```

### 3.2 TransformStream 链

```
原始 Stream (ReadableStream)
    ↓
SSEParserTransform ( WHATWG TransformStream )
    ↓
{ event: string, data: any }
    ↓
rewriteStream (自定义 TransformStream)
    ├─▶ 拦截工具调用事件
    ├─▶ 执行 Agent
    ├─▶ 递归调用 /v1/messages
    └─▶ 合并流
    ↓
SSESerializerTransform (WHATWG TransformStream)
    ↓
格式化 SSE Stream
    ↓
HTTP Response
```

### 3.3 SSEParserTransform

**功能**：将 SSE 字节流解析为 JavaScript 对象

**实现**：
```typescript
class SSEParserTransform extends TransformStream<string, SSEEvent> {
  constructor() {
    super({
      transform(chunk, controller) {
        // 解析 SSE 格式
        const lines = chunk.split('\n');
        for (const line of lines) {
          if (line.startsWith('event: ')) {
            event = line.slice(7);
          } else if (line.startsWith('data: ')) {
            data = line.slice(6);
          }
        }
        controller.enqueue({ event, data: JSON.parse(data) });
      }
    });
  }
}
```

**关键代码**：`src/utils/SSEParser.transform.ts` (2616 行)

### 3.4 SSESerializerTransform

**功能**：将 JavaScript 对象序列化为 SSE 格式

**实现**：
```typescript
class SSESerializerTransform extends TransformStream<SSEEvent, string> {
  constructor() {
    super({
      transform({event, data}, controller) {
        controller.enqueue(`event: ${event}\ndata: ${JSON.stringify(data)}\n\n`);
      }
    });
  }
}
```

**关键代码**：`src/utils/SSESerializer.transform.ts` (909 行)

### 3.5 rewriteStream

**功能**：重写 SSE 流，拦截工具调用

**位置**：`src/utils/rewriteStream.ts` (957 行)

**签名**：
```typescript
function rewriteStream<T>(
  stream: ReadableStream<SSEEvent>,
  transformFn: (data: SSEEvent, controller: TransformStreamDefaultController<T>) => Promise<T | undefined>
): ReadableStream<T>
```

**关键逻辑**（在 index.ts）：
```typescript
const toolMessages: any[] = [];
const assistantMessages: any[] = [];
let currentAgent: IAgent;
let currentToolIndex = -1;
let currentToolName = '';
let currentToolArgs = '';
let currentToolId = '';

return rewriteStream(eventStream, async (data, controller) => {
  // 1. 检测工具调用开始
  if (data.event === 'content_block_start' && data.data.content_block?.name) {
    const agent = req.agents.find(name =>
      agentsManager.getAgent(name)?.tools.get(data.data.content_block.name));

    if (agent) {
      currentAgent = agentsManager.getAgent(agent);
      currentToolIndex = data.data.index;
      currentToolName = data.data.content_block.name;
      currentToolId = data.data.content_block.id;
      return undefined; // 拦截此事件
    }
  }

  // 2. 收集工具参数
  if (currentToolIndex > -1 &&
      data.data.index === currentToolIndex &&
      data.data.delta?.type === 'input_json_delta') {
    currentToolArgs += data.data.delta.partial_json;
    return undefined; // 拦截此事件
  }

  // 3. 工具调用完成
  if (currentToolIndex > -1 &&
      data.data.index === currentToolIndex &&
      data.data.type === 'content_block_stop') {
    try {
      const args = JSON5.parse(currentToolArgs);

      // 记录工具使用
      assistantMessages.push({
        type: "tool_use",
        id: currentToolId,
        name: currentToolName,
        input: args
      });

      // 执行 Agent 处理
      const toolResult = await currentAgent?.tools
        .get(currentToolName)?.handler(args, {req, config});

      // 构建工具结果消息
      toolMessages.push({
        "tool_use_id": currentToolId,
        "type": "tool_result",
        "content": toolResult
      });

      // 重置状态
      currentAgent = undefined;
      currentToolIndex = -1;

    } catch (e) {
      console.error(e);
    }

    return undefined; // 拦截此事件
  }

  // 4. 消息结束，有工具调用？
  if (data.event === 'message_delta' && toolMessages.length > 0) {
    // 重写 messages
    req.body.messages.push({
      role: 'assistant',
      content: assistantMessages
    });
    req.body.messages.push({
      role: 'user',
      content: toolMessages
    });

    // 递归调用
    const response = await fetch(`http://127.0.0.1:${config.PORT}/v1/messages`, {
      method: "POST",
      headers: {...},
      body: JSON.stringify(req.body)
    });

    const stream = response.body!.pipeThrough(new SSEParserTransform());
    const reader = stream.getReader();

    while (true) {
      const {value, done} = await reader.read();
      if (done) break;

      // 过滤 message_start/stop
      if (['message_start', 'message_stop'].includes(value.event)) {
        continue;
      }

      // 检查流是否可写
      if (!controller.desiredSize) break;

      // 转发事件
      controller.enqueue(value);
    }

    return undefined; // 不返回原始事件
  }

  // 5. 返回原始事件
  return data;
})
```

### 3.6 多路流复制（tee）

**用途**：原始流 + 克隆流（用于后台读取 usage）

```typescript
const [originalStream, clonedStream] = payload.tee();

// 后台读取克隆流
const read = async (stream: ReadableStream) => {
  const reader = stream.getReader();
  try {
    while (true) {
      const {done, value} = await reader.read();
      if (done) break;

      const dataStr = new TextDecoder().decode(value);

      // 只处理 message_delta
      if (!dataStr.startsWith("event: message_delta")) continue;

      const str = dataStr.slice(27); // 移除前缀
      try {
        const message = JSON.parse(str);
        sessionUsageCache.put(req.sessionId, message.usage);
      } catch {}
    }
  } catch (e) {
    if (e.name === 'AbortError') {
      console.error('Stream closed');
    } else {
      console.error('Error:', e);
    }
  } finally {
    reader.releaseLock();
  }
};

read(clonedStream); // 后台执行
return originalStream; // 返回给客户端
```

## 四、核心算法

### 4.1 Token 计数算法

```typescript
export function calculateTokenCount(
  messages: MessageParam[],
  system: any,
  tools: Tool[]
): number {
  let tokenCount = 0;
  const enc = get_encoding("cl100k_base");

  // 1. 消息 Token
  messages.forEach(message => {
    if (typeof message.content === "string") {
      tokenCount += enc.encode(message.content).length;
    } else if (Array.isArray(message.content)) {
      message.content.forEach(part => {
        if (part.type === "text") {
          tokenCount += enc.encode(part.text).length;
        } else if (part.type === "tool_use") {
          tokenCount += enc.encode(JSON.stringify(part.input)).length;
        } else if (part.type === "tool_result") {
          const content = typeof part.content === "string"
            ? part.content
            : JSON.stringify(part.content);
          tokenCount += enc.encode(content).length;
        }
      });
    }
  });

  // 2. 系统提示 Token
  if (typeof system === "string") {
    tokenCount += enc.encode(system).length;
  } else if (Array.isArray(system)) {
    system.forEach(item => {
      if (item.type === "text" && typeof item.text === "string") {
        tokenCount += enc.encode(item.text).length;
      }
    });
  }

  // 3. 工具描述 Token
  tools?.forEach(tool => {
    tokenCount += enc.encode(tool.name + tool.description).length;
    tokenCount += enc.encode(JSON.stringify(tool.input_schema)).length;
  });

  return tokenCount;
}
```

**复杂度**：O(n)，n = 总字符数

**优化点**：
- 所有字符串只 encode 一次
- 增量计算（流式）
- 缓存结果（sessionUsageCache）

### 4.2 LRU 缓存算法

```typescript
import { LRUCache } from "lru-cache";

// sessionProjectCache
const sessionProjectCache = new LRUCache<string, string | null>({
  max: 1000,           // 最大条目
  ttl: null,           // 不过期
});

// ImageCache（带 TTL）
class ImageCache {
  constructor(maxSize = 100) {
    this.cache = new CacheClass({
      max: maxSize,
      ttl: 5 * 60 * 1000,  // 5分钟
    });
  }
}
```

**复杂度**：
- get: O(1)
- set: O(1)
- 淘汰: O(log n)

**策略**：最近最少使用（Least Recently Used）

### 4.3 项目查找算法

```typescript
export async function searchProjectBySession(
  sessionId: string
): Promise<string | null> {
  // 1. 检查缓存
  if (sessionProjectCache.has(sessionId)) {
    return sessionProjectCache.get(sessionId)!;
  }

  try {
    // 2. 打开项目目录
    const dir = await opendir(CLAUDE_PROJECTS_DIR);
    const folderNames: string[] = [];

    for await (const dirent of dir) {
      if (dirent.isDirectory()) {
        folderNames.push(dirent.name);
      }
    }

    // 3. 并发检查所有项目
    const checkPromises = folderNames.map(async (folderName) => {
      const sessionFilePath = join(
        CLAUDE_PROJECTS_DIR,
        folderName,
        `${sessionId}.jsonl`
      );
      try {
        const fileStat = await stat(sessionFilePath);
        return fileStat.isFile() ? folderName : null;
      } catch {
        return null;
      }
    });

    const results = await Promise.all(checkPromises);

    // 4. 返回第一个匹配
    for (const result of results) {
      if (result) {
        sessionProjectCache.set(sessionId, result);
        return result;
      }
    }

    // 5. 缓存未找到
    sessionProjectCache.set(sessionId, null);
    return null;
  } catch (error) {
    sessionProjectCache.set(sessionId, null);
    return null;
  }
}
```

**复杂度**：O(n)，n = 项目数
**优化**：
- 并发文件检查（Promise.all）
- 缓存结果
- 负面缓存（null）

### 4.4 日志轮转算法

```typescript
import { createStream } from "rotating-file-stream";

const generator = (time, index) => {
  if (!time) time = new Date();

  const pad = num => (num > 9 ? "" : "0") + num;
  const month = time.getFullYear() + "" + pad(time.getMonth() + 1);
  const day = pad(time.getDate());
  const hour = pad(time.getHours());
  const minute = pad(time.getMinutes());

  return `./logs/ccr-${month}${day}${hour}${minute}${pad(time.getSeconds())}${index ? `_${index}` : ''}.log`;
};

const stream = createStream(generator, {
  path: HOME_DIR,
  maxFiles: 3,
  interval: "1d",
  maxSize: "50M",
  compress: false,
});
```

**轮转触发条件**：
- 时间：1 天（interval）
- 大小：50MB（maxSize）
- 文件数：3 个（maxFiles）

**保留策略**：
- 超出 maxFiles 删除最旧文件
- 超出 maxSize 创建新文件

## 五、数据结构

### 5.1 配置数据结构

```typescript
interface RouterConfig {
  default: string;              // 格式: "provider,model"
  background?: string;
  think?: string;
  longContext?: string;
  longContextThreshold?: number;  // 默认 60000
  webSearch?: string;
  image?: string;
}

interface Provider {
  name: string;
  api_base_url: string;
  api_key: string;              // 支持环境变量: $VAR
  models: string[];
  transformer?: TransformerConfig;
}

interface TransformerConfig {
  use: Array<string | [string, any]>;
  [modelName: string]: {
    use: Array<string | [string, any]>;
  };
}

interface Config {
  APIKEY?: string;
  HOST?: string;
  PORT?: number;
  PROXY_URL?: string;
  LOG?: boolean;
  LOG_LEVEL?: string;
  API_TIMEOUT_MS?: number;
  NON_INTERACTIVE_MODE?: boolean;
  REWRITE_SYSTEM_PROMPT?: string;
  CUSTOM_ROUTER_PATH?: string;
  Providers: Provider[];
  Router: RouterConfig;
}
```

### 5.2 SSE 事件数据结构

```typescript
interface SSEEvent {
  event: string;                // "message_start" | "content_block_start" | ...
  data: any;                    // 事件数据
}

// message_start
type MessageStart = {
  type: "message_start";
  message: {
    id: string;
    type: "message";
    role: "assistant";
    content: any[];
    model: string;
    stop_sequence: null | string;
    usage: {
      input_tokens: number;
      output_tokens: number;
    };
  };
};

// content_block_start
type ContentBlockStart = {
  type: "content_block_start";
  index: number;
  content_block: {
    type: "text" | "tool_use";
    text?: string;
    name?: string;              // 工具名
    input?: any;                // 工具输入
    id?: string;                // 工具ID
  };
};

// content_block_delta
type ContentBlockDelta = {
  type: "content_block_delta";
  index: number;
  delta: {
    type: "text_delta" | "input_json_delta";
    text?: string;
    partial_json?: string;      // JSON 片段
  };
};

// content_block_stop
type ContentBlockStop = {
  type: "content_block_stop";
  index: number;
};

// message_delta
type MessageDelta = {
  type: "message_delta";
  delta: {
    stop_sequence?: string;
  };
  usage: {
    output_tokens: number;
  };
};

// message_stop
type MessageStop = {
  type: "message_stop";
};
```

### 5.3 消息数据结构

```typescript
interface MessageParam {
  role: "user" | "assistant";
  content: string | ContentBlock[];
}

type ContentBlock =
  | { type: "text"; text: string }
  | { type: "image"; source: ImageSource }
  | { type: "tool_use"; id: string; name: string; input: any }
  | { type: "tool_result"; tool_use_id: string; content: any };

interface ImageSource {
  type: "base64";
  media_type: "image/jpeg" | "image/png" | "image/gif" | "image/webp";
  data: string;
}

interface Tool {
  name: string;
  description: string;
  input_schema: any;            // JSON Schema
}

interface MessageCreateParamsBase {
  model: string;                // "provider,model" 或其他格式
  messages: MessageParam[];
  system?: string | SystemBlock[];
  tools?: Tool[];
  max_tokens?: number;
  metadata?: {
    user_id?: string;           // "{user}_session_{sessionId}"
  };
  /**
   * @beta
   */
  thinking?: {
    type: "enabled" | "disabled";
  };
}
```

### 5.4 缓存数据结构

```typescript
interface Usage {
  input_tokens: number;
  output_tokens: number;
}

// LRU Cache (sessionUsageCache)
// Key: sessionId
// Value: Usage

// LRU Cache (sessionProjectCache)
// Key: sessionId
// Value: projectName | null

// LRU Cache (ImageCache)
interface ImageCacheEntry {
  source: any;
  timestamp: number;
}
// Key: imageId / hash
// Value: ImageCacheEntry
```

### 5.5 Agent 数据结构

```typescript
interface IAgent {
  name: string;
  tools: Map<string, ITool>;
  shouldHandle(req: any, config: any): boolean;
  reqHandler(req: any, config: any): void;
}

interface ITool {
  name: string;
  description: string;
  input_schema: any;
  handler(args: any, context: {
    req: any;
    config: any;
  }): Promise<any>;
}

// Agent 工具注册格式
interface RegisteredTool {
  name: string;
  description: string;
  input_schema: any;
}
```

## 六、进程管理

### 6.1 PID 文件

**位置**：`~/.claude-code-router/ccr.pid`

**格式**：
```
{pid}\n
```

**生命周期**：
```
┌─────────────┐
│ ccr start   │
└──────┬──────┘
       │
       ▼
┌────────────────────┐
│ 保存 PID 到文件    │
│ savePid(process.pid)│
└──────┬─────────────┘
       │
       │  服务运行中
       │
       ▼
┌────────────────────┐
│ 接收 SIGTERM       │
│ (ccr stop)         │
└──────┬─────────────┘
       │
       ▼
┌────────────────────┐
│ cleanupPidFile()   │
│ 删除 PID 文件      │
└──────┬─────────────┘
       │
       ▼
┌─────────────┐
│ 进程退出    │
└─────────────┘
```

**关键函数**：`src/utils/processCheck.ts`

```typescript
async function savePid(pid: number): Promise<void> {
  await writeFile(PID_FILE, pid.toString());
}

function cleanupPidFile(): void {
  try {
    unlinkSync(PID_FILE);
  } catch {}
}

async function isServiceRunning(): Promise<boolean> {
  if (!existsSync(PID_FILE)) return false;

  const pid = parseInt(readFileSync(PID_FILE, "utf-8"));

  try {
    process.kill(pid, 0); // 检查进程是否存在
    return true;
  } catch {
    cleanupPidFile();
    return false;
  }
}
```

**原理**：`process.kill(pid, 0)` - 发送 0 号信号检查进程是否存在，不实际发送信号。

### 6.2 后台进程启动

```typescript
// 在 cli.ts:code 命令中
if (!isRunning) {
  const cliPath = join(__dirname, "cli.js");
  const startProcess = spawn("node", [cliPath, "start"], {
    detached: true,     // 独立进程组
    stdio: "ignore",    // 分离标准流
  });

  startProcess.unref(); // 父进程不等待子进程

  // 等待服务就绪
  await waitForService();
}
```

**关键点**：
- `detached: true` - 创建新进程组，父进程退出不影响子进程
- `stdio: "ignore"` - 分离标准输入输出，避免继承
- `unref()` - 父进程不保持对子进程的引用，可正常退出

### 6.3 优雅关闭

```typescript
// 在 index.ts
process.on("SIGINT", () => {
  console.log("Received SIGINT, cleaning up...");
  cleanupPidFile();
  process.exit(0);
});

process.on("SIGTERM", () => {
  cleanupPidFile();
  process.exit(0);
});
```

**信号**：
- SIGINT：Ctrl+C
- SIGTERM：kill 命令

## 七、错误处理策略

### 7.1 全局错误处理

```typescript
// Uncaught Exception
process.on("uncaughtException", (err) => {
  server.logger.error("Uncaught exception:", err);
  // 注意：不退出进程，保持服务运行
});

// Unhandled Rejection
process.on("unhandledRejection", (reason, promise) => {
  server.logger.error("Unhandled rejection at:", promise, "reason:", reason);
  // 注意：不退出进程
});
```

**设计决策**：
- 记录错误但不退出进程
- 保持服务可用性（高可用）
- 需要监控日志及时发现错误

### 7.2 流错误处理

```typescript
// Agent 错误隔离
if (currentToolIndex > -1 && data.data.type === 'content_block_stop') {
  try {
    const args = JSON5.parse(currentToolArgs);
    const toolResult = await currentAgent?.handler(...);
  } catch (e) {
    console.error(e);  // 只记录，不影响主流程
  }
  return undefined;
}

// 流读取错误
while (true) {
  try {
    const {value, done} = await reader.read();
    if (done) break;
    controller.enqueue(value);
  } catch (readError: any) {
    if (readError.name === 'AbortError' ||
        readError.code === 'ERR_STREAM_PREMATURE_CLOSE') {
      abortController.abort();
      break;  // 优雅退出
    }
    throw readError;  // 其他错误继续抛出
  }
}
```

**错误类型**：
- `AbortError`：主动取消
- `ERR_STREAM_PREMATURE_CLOSE`：流提前关闭
- 其他错误：重新抛出

### 7.3 请求错误处理

```typescript
// 在递归调用中
if (!response.ok) {
  console.error('API call failed');
  return undefined;  // 不抛出，不影响客户端
}

// 在 Router 中
try {
  const model = await getUseModel(...);
  req.body.model = model;
} catch (error) {
  req.log.error(`Error in router: ${error.message}`);
  req.body.model = config.Router!.default;  // 降级到默认模型
}
```

**降级策略**：
- API 调用失败：返回 undefined，不中断客户端
- 路由失败：降级到默认模型
- Agent 执行失败：捕获记录，不影响主流程

### 7.4 Fastify 错误处理

```typescript
// 在 fastify hook
server.addHook("onError", async (request, reply, error) => {
  event.emit('onError', request, reply, error);
});

// 在 onSend hook 中处理错误
if (typeof payload === 'object') {
  if (payload.error) {
    return done(payload.error, null);
  }
}
```

## 八、监控与可观测性

### 8.1 日志监控

**日志级别**：
- fatal：致命错误
- error：错误
- warn：警告
- info：信息
- debug：调试
- trace：详细跟踪

**日志内容**：
- HTTP 请求/响应
- API 调用
- 路由决策
- Token 计数
- Agent 调用
- 错误堆栈

**日志查询**：
```bash
# 查看最近服务器日志
ls -lt ~/.claude-code-router/logs/*.log | head -5

# 实时查看
tail -f ~/.claude-code-router/logs/ccr-*.log

# 查看应用日志
tail -f ~/.claude-code-router/claude-code-router.log
```

### 8.2 状态检查

```bash
# CLI 状态检查
$ ccr status
Service is running
  PID: 12345
  URL: http://127.0.0.1:3456

# 健康检查端点
$ curl http://127.0.0.1:3456/api/status
{"status": "ok", "uptime": 3600}
```

### 8.3 性能指标

**Token 使用**：
```typescript
// sessionUsageCache
{
  "input_tokens": 15234,
  "output_tokens": 892
}
```

**路由统计**：
```typescript
// 从日志分析
req.log.info(`Using model: ${model}`);
req.log.info(`Token count: ${tokenCount}`);
```

### 8.4 Web UI 监控

端点：
- GET /ui/ - 配置界面
- GET /api/config - 查看配置
- GET /api/transformers - 查看转换器
- GET /api/logs/files - 查看日志文件列表
- GET /api/logs?file=xxx - 查看日志内容

**用途**：
- 可视化配置管理
- 实时查看日志
- 检查服务状态

### 8.5 状态栏工具（Beta）

```bash
# 集成状态栏
$ ccr statusline < input.json
```

**输入**：
```json
{
  "model": "openrouter,claude-3.5-sonnet",
  "tokenCount": 15000,
  "sessionId": "abc123"
}
```

**输出**：格式化的状态文本

**关键代码**：`src/utils/statusline.ts` (23860 行)

## 九、技术栈分析

### 9.1 运行时

**Node.js**：
- 异步 I/O 高性能
- WHATWG Streams 原生支持（v16+）
- 生态丰富

### 9.2 HTTP 框架

**Fastify + @musistudio/llms**：

Fastify：
- 性能比 Express 快 2-3 倍
- 自动 JSON 解析/序列化
- Schema 验证
- Hook 插件系统

@musistudio/llms：
- 封装 LLM 交互逻辑
- Transformer 系统
- 多提供商支持

### 9.3 TypeScript

**优势**：
- 类型安全
- 更好的 IDE 支持
- 重构安全
- 文档即代码

**配置**：`tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022"],
    "moduleResolution": "node",
    "outDir": "dist",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true
  }
}
```

### 9.4 构建工具

**esbuild**：
- 极快的构建速度（Go 实现）
- 支持 TypeScript
- Tree shaking
- 无需额外配置

**配置**：`scripts/build.js`
```javascript
require("esbuild").build({
  entryPoints: ["src/cli.ts"],
  bundle: true,
  platform: "node",
  target: "node16",
  outfile: "dist/cli.js",
  external: ["@musistudio/llms", ...],
  banner: { js: "#!/usr/bin/env node" }
});
```

### 9.5 核心库

**tiktoken**：
- OpenAI 的 Token 编码
- 支持 cl100k_base
- 高性能 C++ 实现

**lru-cache**：
- LRU 缓存
- 支持 TTL
- 内存限制

**rotating-file-stream**：
- 日志轮转
- 按时间/大小分割
- 自动清理

**JSON5**：
- 宽松的 JSON 解析
- 支持注释、尾随逗号
- 用于解析部分 JSON（工具参数）

**fastify-static**：
- 静态文件服务
- 缓存控制
- 性能优化

### 9.6 协议

**SSE (Server-Sent Events)**：
- HTTP 流式响应
- 单向推送
- 自动重连
- 适合 LLM 流式响应

**优势**：
- 基于 HTTP，无额外开销
- 浏览器原生支持
- EventSource API
- 自动处理重连

### 9.7 Bearer Token 认证

**格式**：
```
Authorization: Bearer {token}
```

**验证**：
```typescript
const bearerToken = authHeader.replace("Bearer ", "");
if (bearerToken !== config.APIKEY) {
  throw new Error("Invalid API key");
}
```

**替代方案**：
```
x-api-key: {token}
```

## 十、性能调优建议

### 10.1 Token 计数优化

**当前**：每个请求重新计算

**优化**：
1. **增量更新**：只计算新增消息
2. **缓存**：按会话缓存 Token 计数
3. **预计算**：消息编辑时预计算

### 10.2 缓存优化

**当前**：LRU Cache，1000 条目

**优化**：
1. **分层缓存**：
   - L1：内存（LRU）
   - L2：Redis（分布式）
2. **缓存预热**：启动时预加载常用配置
3. **TTL 调优**：根据使用模式调整

### 10.3 并发优化

**当前**：单线程 Node.js

**优化**：
1. **Cluster 模式**：多进程
2. **Worker Threads**：CPU 密集型任务（Token 计数）
3. **负载均衡**：Nginx / PM2

### 10.4 内存优化

**监控**：
```bash
node --inspect dist/cli.js start
# Chrome DevTools → Memory
```

**优化**：
1. 流式处理大响应
2. 及时释放缓存
3. 限制并发请求
4. 设置 max-old-space-size

### 10.5 网络优化

**HTTP 客户端**：
```typescript
// 使用连接池
const httpAgent = new http.Agent({
  keepAlive: true,
  maxSockets: 50,
});

// 使用 HTTP/2
const http2Client = http2.connect('https://api.openai.com');
```

**优化**：
1. Keep-Alive 复用连接
2. HTTP/2 多路复用
3. 请求合并（批量）
4. CDN 加速（静态资源）

---

**文档生成时间**: 2025-11-13
**分析版本**: v1.0.66
**文档作者**: Claude Code (Sonnet 4.5)
