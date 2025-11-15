# Claude Code Router 模块设计文档

## 一、架构分层

```
┌─────────────────────────────────────────────────┐
│                  CLI 层                         │
│  (cli.ts - 命令解析与生命周期管理)              │
├─────────────────────────────────────────────────┤
│                服务层                           │
│  (index.ts - 核心业务逻辑)                      │
├─────────────────────────────────────────────────┤
│              HTTP 服务层                        │
│  (server.ts - API 端点 & Web UI)               │
├─────────────────────────────────────────────────┤
│              插件层                             │
│  - Agents (图像处理等)                          │
│  - Transformers (请求转换)                      │
├─────────────────────────────────────────────────┤
│              工具层                             │
│  - Router (路由引擎)                            │
│  - Cache (LRU 缓存)                            │
│  - Status (状态监控)                           │
│  - SSE Parser/Serializer (流处理)              │
└─────────────────────────────────────────────────┘
```

## 二、CLI 模块（src/cli.ts）

### 职责
命令行接口与用户交互

### 核心功能

**1. 命令解析**
```typescript
支持的命令：
- start：启动服务
- stop：停止服务
- restart：重启服务
- status：显示状态
- statusline：集成状态栏
- code：执行 Claude Code 命令
- model：交互式模型配置
- ui：打开 Web UI
- -v/version：显示版本
- -h/help：显示帮助
```

**2. 进程管理**
- PID 文件管理（`~/.claude-code-router/ccr.pid`）
- 进程守护与后台运行
- 优雅的启动/停止（Graceful Shutdown）

**3. 服务生命周期**
```typescript
// 启动流程
1. 检查服务是否已运行
2. 创建子进程启动服务（detached: true）
3. 等待服务就绪（waitForService）
4. 执行用户命令

// 停止流程
1. 读取 PID 文件
2. 发送 SIGTERM 信号
3. 清理 PID 文件
```

**4. 浏览器集成**
- 跨平台浏览器自动打开（Windows: start, macOS: open, Linux: xdg-open）
- UI 模式自动启动服务

**5. 配置初始化**
- UI 模式下自动初始化默认配置
- 备份现有配置文件
- 生成最小化配置模板

### 关键函数

```typescript
// 等待服务就绪
async function waitForService(timeout = 10000): Promise<boolean>

// 主命令处理
async function main(): Promise<void>

// 平台相关的浏览器打开
const openCommand = platform === "darwin" ? `open ${url}` : ...
```

### 设计模式
- **命令模式**：每个命令独立处理逻辑
- **工厂模式**：spawn 创建子进程

## 三、核心服务模块（src/index.ts）

### 职责
应用初始化和请求处理管道编排

### 核心功能

**1. 应用初始化**
```typescript
async function run(options: RunOptions = {})
```

初始化流程：
```
1. 检查服务是否已运行（防止重复启动）
2. 初始化 Claude 配置（~/.claude.json）
3. 初始化目录结构（logs/）
4. 清理旧日志文件
5. 加载和解析配置
6. 安全限制：无 API Key 强制绑定 127.0.0.1
7. 保存 PID
8. 配置日志系统
9. 创建 HTTP 服务器
10. 注册全局错误处理器
11. 注册 Fastify Hooks
12. 启动服务器
```

**2. Claude 配置初始化**
```typescript
async function initializeClaudeConfig()
```

生成 Claude Code 所需的配置文件：
```json
{
  "numStartups": 184,
  "autoUpdaterStatus": "enabled",
  "userID": "<随机64位字符串>",
  "hasCompletedOnboarding": true,
  "lastOnboardingVersion": "1.0.17",
  "projects": {}
}
```

**3. 请求处理管道**

Fastify Hooks 链：
```
preHandler (Authentication) →
preHandler (Agent 处理) →
preHandler (路由决策) →
onError (错误处理) →
onSend (响应处理)
```

**4. Agent 系统集成**

处理流程：
```typescript
// 1. 检查是否需要 Agent
for (const agent of agentsManager.getAllAgents()) {
  if (agent.shouldHandle(req, config)) {
    useAgents.push(agent.name);
    agent.reqHandler(req, config);
    req.body.tools.unshift(...agent.tools);
  }
}

// 2. 路由决策
await router(req, reply, { config, event });
```

**5. 流式响应处理**

复杂的流式处理管道：
```typescript
// 当响应是 ReadableStream 且使用了 Agent
if (payload instanceof ReadableStream && req.agents) {
  const eventStream = payload.pipeThrough(new SSEParserTransform());

  const rewrittenStream = rewriteStream(eventStream, async (data, controller) => {
    // 1. 检测工具调用开始
    if (data.event === 'content_block_start' && data?.data?.content_block?.name) {
      currentAgent = agentsManager.getAgent(agent);
      currentToolIndex = data.data.index;
      // ...
    }

    // 2. 收集工具参数
    if (currentToolIndex > -1 && data.data?.delta?.type === 'input_json_delta') {
      currentToolArgs += data.data?.delta?.partial_json;
    }

    // 3. 工具调用完成，执行 Agent
    if (currentToolIndex > -1 && data.data.type === 'content_block_stop') {
      const args = JSON5.parse(currentToolArgs);
      const toolResult = await currentAgent?.tools.get(currentToolName)?.handler(args, {req, config});

      // 4. 重写 messages，递归调用
      req.body.messages.push({role: 'assistant', content: assistantMessages});
      req.body.messages.push({role: 'user', content: toolMessages});

      const response = await fetch(`http://127.0.0.1:${config.PORT}/v1/messages`, {
        method: "POST",
        headers: {'x-api-key': config.APIKEY, 'content-type': 'application/json'},
        body: JSON.stringify(req.body)
      });

      // 5. 将递归响应加入流
      const stream = response.body!.pipeThrough(new SSEParserTransform());
      const reader = stream.getReader();
      while (true) {
        const {value, done} = await reader.read();
        if (done) break;
        controller.enqueue(value);
      }
    }

    return data; // 返回原始数据
  }).pipeThrough(new SSESerializerTransform());

  return done(null, rewrittenStream);
}
```

**6. 全局错误处理**
```typescript
// 防止服务崩溃
process.on("uncaughtException", (err) => {
  server.logger.error("Uncaught exception:", err);
});

process.on("unhandledRejection", (reason, promise) => {
  server.logger.error("Unhandled rejection at:", promise, "reason:", reason);
});
```

**7. 日志系统**
```typescript
// 使用 rotating-file-stream
const generator = (time, index) => `./logs/ccr-${timestamp}${index}.log`;

const loggerConfig = {
  level: config.LOG_LEVEL || "debug",
  stream: createStream(generator, {
    path: HOME_DIR,
    maxFiles: 3,           // 最多保留3个文件
    interval: "1d",        // 每天轮转
    maxSize: "50M"         // 最大50MB
  })
};
```

### 关键函数

```typescript
// Token 计数
export function calculateTokenCount(messages, system, tools): number

// 项目特定路由配置
async function getProjectSpecificRouter(req): Promise<RouterConfig | undefined>

// 模型选择
async function getUseModel(req, tokenCount, config, lastUsage): Promise<string>

// 项目查找
export async function searchProjectBySession(sessionId): Promise<string | null>
```

### 设计模式

- **管道模式**：请求处理管道
- **观察者模式**：EventEmitter 事件系统
- **策略模式**：路由策略
- **中间件模式**：Fastify Hooks

## 四、HTTP 服务模块（src/server.ts）

### 职责
REST API 与 Web UI 服务

### API 端点设计

**1. Anthropic 兼容 API**
```typescript
POST /v1/messages
- 核心消息接口
- 完全兼容 Anthropic Messages API
- 支持流式和非流式响应

POST /v1/messages/count_tokens
- Token 计数
- 使用 tiktoken 计算
```

**2. 配置管理 API**
```typescript
GET /api/config
- 读取配置文件
- 返回 JSON 配置

POST /api/config
- 保存配置文件
- 自动备份原有配置
- 权限验证

GET /api/transformers
- 获取所有可用转换器
- 返回名称和端点信息
```

**3. 服务管理 API**
```typescript
POST /api/restart
- 重启服务
- 1秒延迟后 spawn 新进程
- 异步执行
```

**4. 版本更新 API**
```typescript
GET /api/update/check
- 检查 npm 更新
- 返回是否有更新、最新版本、更新日志

POST /api/update/perform
- 执行 npm 更新
- 需要完整访问权限
```

**5. 日志管理 API**
```typescript
GET /api/logs/files
- 列出所有日志文件
- 按修改时间倒序排列
- 返回文件名、路径、大小、修改时间

GET /api/logs?file=<path>
- 读取日志内容
- 默认读取 app.log
- 返回日志行数组

DELETE /api/logs?file=<path>
- 清空日志文件
- 写入空内容
```

**6. Web UI**
```typescript
GET /ui/*
- 静态文件服务
- 基于 dist/ 目录
- 1小时缓存

GET /ui
- 重定向到 /ui/
```

### 静态资源管理

```typescript
// 注册静态文件服务
server.app.register(fastifyStatic, {
  root: join(__dirname, "..", "dist"),
  prefix: "/ui/",
  maxAge: "1h"
});

// 重定向 /ui → /ui/
server.app.get("/ui", async (_, reply) => {
  return reply.redirect("/ui/");
});
```

### 关键函数

```typescript
// 创建服务器
export function createServer(config): Server

// 日志文件列表
async function getLogFiles(): Promise<LogFile[]>

// 日志内容读取
function readLogFile(filePath: string): string[]

// 日志清理
function clearLogFile(filePath: string): void
```

### 设计模式

- **RESTful API**：标准的 REST 设计
- **控制器模式**：每个端点独立处理
- **中间件模式**：权限验证、日志等

## 五、路由引擎（src/utils/router.ts）

### 职责
智能路由决策

### 核心功能

**1. Token 计数**
```typescript
export function calculateTokenCount(messages, system, tools): number
```

算法：
- 使用 tiktoken（cl100k_base）
- 文本消息：encode 后长度
- 工具调用：encode(input) 长度
- 工具结果：encode(content) 长度
- 系统提示：encode(system) 长度
- 工具描述：encode(name + description) + encode(JSON.stringify(schema))

**2. 路由决策算法**

优先级顺序：
```
1. 自定义路由脚本（最高优先级）
   - 加载 CUSTOM_ROUTER_PATH
   - 传入 req, config, event
   - 返回 "provider,model" 或 null

2. 项目特定配置
   - sessionConfigPath: ~/.claude-code-router/projects/{project}/{sessionId}.json
   - projectConfigPath: ~/.claude-code-router/projects/{project}/config.json
   - 支持项目级 Router 覆盖

3. 显式模型指定
   - req.body.model 包含逗号: "provider,model"
   - 验证提供商和模型存在

4. 长上下文路由
   - tokenCount > longContextThreshold (默认 60K)
   - lastUsage.input_tokens > 60K && tokenCount > 20K
   - 使用 Router.longContext

5. 子 Agent 模型指定
   - 检测 system[1].text: <CCR-SUBAGENT-MODEL>provider,model</CCR-SUBAGENT-MODEL>
   - 提取并移除标记
   - 返回指定模型

6. Haiku 后台路由
   - req.body.model 包含 "claude" 和 "haiku"
   - 且 config.Router.background 存在
   - 切换到后台模型

7. Web 搜索路由（优先级高于思考）
   - req.body.tools 包含 web_search 类型
   - 且 Router.webSearch 存在
   - 使用搜索模型

8. 思考模式路由
   - req.body.thinking 存在
   - 且 Router.think 存在
   - 使用推理模型

9. 默认模型（兜底）
   - Router.default
```

**3. 项目识别**
```typescript
export async function searchProjectBySession(sessionId): Promise<string | null>
```

基于文件系统扫描：
- 查找 ~/.claude-code-router/projects/*/{sessionId}.jsonl
- 使用 LR
UCache 缓存结果（最大1000条目）
- 并发扫描提高性能

**4. 项目特定路由**
```typescript
async function getProjectSpecificRouter(req)
```

查找顺序：
1. session 配置文件（{sessionId}.json）
2. project 配置文件（config.json）
3. 返回 undefined（使用全局配置）

### 缓存设计

**1. sessionProjectCache**
```typescript
const sessionProjectCache = new LRUCache<string, string | null>({
  max: 1000,
});

Key: sessionId
Value: projectName | null
TTL: 默认（无过期）
```

缓存策略：
- null 值表示找不到项目（避免重复扫描）
- 出错时缓存 null（出错时也避免重复）

### 关键函数

```typescript
// Token 计数（全局函数）
export function calculateTokenCount(messages, system, tools): number

// 路由中间件（Fastify preHandler）
export async function router(req, res, context): Promise<void>

// 项目特定路由配置
async function getProjectSpecificRouter(req): Promise<RouterConfig | undefined>

// 模型选择
async function getUseModel(req, tokenCount, config, lastUsage): Promise<string>

// 项目查找
export async function searchProjectBySession(sessionId): Promise<string | null>
```

### 设计模式

- **策略模式**：不同的路由策略
- **缓存模式**：LRU 缓存
- **责任链模式**：按优先级顺序匹配

## 六、Agent 系统（src/agents/）

### 职责
功能扩展插件系统

### 架构设计

**核心接口**
```typescript
// src/agents/type.ts
interface IAgent {
  name: string;                    // Agent 名称
  tools: Map<string, ITool>;       // 工具集合
  shouldHandle(req, config): boolean;  // 是否处理请求
  reqHandler(req, config): void;   // 请求预处理
}

interface ITool {
  name: string;
  description: string;
  input_schema: any;
  handler(args, context): Promise<any>;  // 工具执行函数
}
```

**Agent 管理器**
```typescript
// src/agents/index.ts
class AgentsManager {
  private agents: Map<string, IAgent>;

  registerAgent(agent: IAgent): void
  getAgent(name: string): IAgent | undefined
  getAllAgents(): IAgent[]
}
```

**内置 Agent**

1. **Image Agent**（src/agents/image.agent.ts）
```typescript
class ImageAgent implements IAgent {
  name = "image";

  // LRU 图像缓存
  private imageCache: ImageCache;

  shouldHandle(req, config): boolean {
    // 检测图像相关工具调用
    return req.body.tools?.some(tool =>
      tool.name === "analyze_image" ||
      tool.name === "image_generation"
    );
  }

  reqHandler(req, config): void {
    // 预处理请求
  }
}
```

**ImageCache 设计**
```typescript
class ImageCache {
  private cache: LRUCache<string, ImageCacheEntry>;

  constructor(maxSize = 100) {
    this.cache = new CacheClass({
      max: maxSize,
      ttl: 5 * 60 * 1000,  // 5分钟过期
    });
  }

  storeImage(id, source): void
  getImage(id): any
  hasImage(hash): boolean
  clear(): void
  size(): number
}
```

**Agent 处理流程**

```
1. Agent 检测
   ↓
2. shouldHandle() 判断
   ↓
3. reqHandler() 预处理
   ↓
4. 注入工具到 req.body.tools
   ↓
5. 路由决策
   ↓
6. 发送请求到 LLM
   ↓
7. 流式响应处理
   ↓
8. 拦截工具调用事件
   ↓
9. 执行 Agent 工具 handler
   ↓
10. 重写 messages，递归调用
```

详细流式处理逻辑见 index.ts 中的 `onSend` Hook。

### 集成点

**在 index.ts 中的集成**：
1. **preHandler Hook**：Agent 检测和工具注入
2. **onSend Hook**：流式响应拦截和工具调用处理

### 扩展方式

**开发新 Agent**：
```typescript
class MyAgent implements IAgent {
  name = "myagent";
  tools = new Map([
    ["mytool", {
      name: "mytool",
      description: "...",
      input_schema: {...},
      handler: async (args, context) => {
        // 工具实现
      }
    }]
  ]);

  shouldHandle(req, config) {
    // 判断逻辑
    return true;
  }

  reqHandler(req, config) {
    // 预处理
  }
}

// 注册
agentsManager.registerAgent(new MyAgent());
```

### 设计模式

- **插件模式**：可插拔的 Agent
- **观察者模式**：工具调用事件
- **策略模式**：不同 Agent 的处理策略

## 七、Transformer 系统

### 职责
请求/响应格式转换

### 架构

**核心模块**：
- 位置：@musistudio/llms 库
- 加载方式：配置文件指定
- 应用方式：全局或模型特定

**内置 Transformers**：

| Transformer | 说明 | 功能 |
|------------|------|------|
| anthropic | Anthropic 原始格式 | 直通转换 |
| openrouter | OpenRouter API | 参数适配、提供商路由 |
| deepseek | DeepSeek API | 深度适配、工具调用优化 |
| gemini | Gemini API | Google 特定参数处理 |
| groq | Groq API | 参数转换 |
| maxtoken | Token 限制 | 设置 max_tokens |
| tooluse | 工具使用优化 | tool_choice 处理 |
| reasoning | 推理内容 | reasoning_content 提取 |
| enhancetool | 工具容错 | 错误处理层 |
| cleancache | 缓存清理 | 移除 cache_control |
| vertex-gemini | Vertex AI | 认证和参数处理 |
| chutes-glm | GLM 4.5 | 非官方支持 |
| qwen-cli | 通义千问 | CLI 支持 |
| rovo-cli | GPT-5 | Rovo Dev CLI |

**配置方式**：
```json
{
  "transformer": {
    "use": ["openrouter"],
    "deepseek-chat": {
      "use": ["tooluse"]
    }
  }
}
```

**参数化配置**：
```json
{
  "transformer": {
    "use": [
      ["maxtoken", {"max_tokens": 16384}]
    ]
  }
}
```

### 自定义 Transformer

**加载方式**：
```json
{
  "transformers": [
    {
      "path": "/path/to/transformer.js",
      "options": {}
    }
  ]
}
```

**Transformer 接口**（推测）：
```typescript
interface Transformer {
  name: string;
  transformRequest?(request, options): Request;
  transformResponse?(response, options): Response;
  endPoint?: string;
}
```

### 应用流程

```
1. 加载配置
   ↓
2. 实例化 Transformers
   ↓
3. 构建转换链
   ↓
4. Request Transform
   ↓
5. 发送请求到 LLM
   ↓
6. Response Transform
   ↓
7. 返回给客户端
```

## 八、缓存系统（src/utils/cache.ts）

### 类型

**1. sessionUsageCache**
```typescript
// 会话用量缓存
interface Usage {
  input_tokens: number;
  output_tokens: number;
}

const sessionUsageCache = new LRUCache<string, Usage>({
  max: 1000,
});
```

用途：
- 长上下文路由决策
- Token 计数对比
- 上次用量参考

**2. sessionProjectCache**
```typescript
// 会话项目映射缓存
const sessionProjectCache = new LRUCache<string, string | null>({
  max: 1000,
});
```

用途：
- 避免重复文件系统扫描
- null 值表示找不到项目
- 出错时缓存 null

**3. ImageCache**
```typescript
// 图像缓存（在 Agent 中）
class ImageCache {
  private cache: LRUCache<string, ImageCacheEntry>;

  constructor(maxSize = 100) {
    this.cache = new CacheClass({
      max: maxSize,
      ttl: 5 * 60 * 1000,  // 5分钟
    });
  }
}
```

用途：
- 图像分析结果缓存
- 减少重复处理
- TTL 自动过期

### 缓存策略

**写入策略**：
- 主动写入：处理完成后立即缓存
- TTL 设置：ImageCache 5 分钟过期

**读取策略**：
- 先查缓存，再查数据源
- null 值也缓存（负面缓存）

**清理策略**：
- LRU 自动淘汰（max 限制）
- TTL 自动过期

## 九、工具模块清单

| 模块 | 文件 | 行数 | 核心功能 |
|------|------|------|----------|
| 缓存 | cache.ts | 1171 | LRU 缓存管理 |
| 关闭处理 | close.ts | 849 | 优雅关闭 |
| Code 命令 | codeCommand.ts | 3152 | Claude Code 调用 |
| 日志清理 | logCleanup.ts | 1377 | 日志文件轮转 |
| 模型选择器 | modelSelector.ts | 13831 | CLI 交互配置 |
| 进程检查 | processCheck.ts | 4083 | PID 文件管理 |
| 流重写 | rewriteStream.ts | 957 | 流内容修改 |
| 状态 | status.ts | 937 | 服务状态检查 |
| 状态栏 | statusline.ts | 23860 | 实时监控工具 |
| 更新 | update.ts | 2261 | 版本更新检查 |
| SSE 解析 | SSEParser.transform.ts | 2616 | SSE 事件解析 |
| SSE 序列化 | SSESerializer.transform.ts | 909 | SSE 事件序列化 |

### 关键工具函数

**processCheck.ts**：
```typescript
async function isServiceRunning(): Promise<boolean>
async function savePid(pid: number): Promise<void>
function cleanupPidFile(): void
async function getServiceInfo(): Promise<ServiceInfo>
```

**status.ts**：
```typescript
async function showStatus(): Promise<void>
```

**update.ts**：
```typescript
async function checkForUpdates(currentVersion): Promise<UpdateInfo>
async function performUpdate(): Promise<UpdateResult>
```

**codeCommand.ts**：
```typescript
function executeCodeCommand(args: string[]): void
```

## 十、配置文件结构

### 配置位置
`~/.claude-code-router/config.json`

### 配置架构

```typescript
interface Config {
  // 基础设置
  APIKEY?: string;              // API 认证密钥
  HOST?: string;                // 监听地址（默认 127.0.0.1）
  PORT?: number;                // 端口（默认 3456）
  PROXY_URL?: string;           // HTTP 代理

  // 日志设置
  LOG?: boolean;                // 是否启用日志
  LOG_LEVEL?: "fatal" | "error" | "warn" | "info" | "debug" | "trace";

  // API 设置
  API_TIMEOUT_MS?: number;      // API 超时毫秒

  // 运行模式
  NON_INTERACTIVE_MODE?: boolean;  // CI/CD 模式

  // 高级功能
  REWRITE_SYSTEM_PROMPT?: string; // 系统提示词重写文件路径
  CUSTOM_ROUTER_PATH?: string;    // 自定义路由脚本

  // 提供商配置
  Providers: Provider[];

  // 路由配置
  Router: RouterConfig;
}

interface Provider {
  name: string;                 // 提供商名称
  api_base_url: string;         // API 端点
  api_key: string;              // API 密钥（支持 $VAR）
  models: string[];             // 可用模型列表
  transformer?: {               // 转换器配置
    use: Array<string | [string, any]>;
    [modelName: string]: {
      use: Array<string | [string, any]>;
    };
  };
}

interface RouterConfig {
  default: string;              // 默认模型（格式："provider,model"）
  background?: string;          // 后台任务模型
  think?: string;               // 思考模式模型
  longContext?: string;         // 长上下文模型
  longContextThreshold?: number; // 长上下文阈值（默认 60000）
  webSearch?: string;           // Web 搜索模型
  image?: string;               // 图像处理模型（Beta）
}
```

### 环境变量支持

配置文件中支持 `$VAR_NAME` 或 `${VAR_NAME}` 语法：
```json
{
  "OPENAI_API_KEY": "$OPENAI_API_KEY",
  "api_key": "$OPENROUTER_API_KEY"
}
```

### 配置文件示例

```json
{
  "APIKEY": "your-secret-key",
  "PROXY_URL": "http://127.0.0.1:7890",
  "LOG": true,
  "LOG_LEVEL": "debug",
  "API_TIMEOUT_MS": 600000,
  "NON_INTERACTIVE_MODE": false,

  "Providers": [
    {
      "name": "openrouter",
      "api_base_url": "https://openrouter.ai/api/v1/chat/completions",
      "api_key": "$OPENROUTER_API_KEY",
      "models": [
        "anthropic/claude-3.5-sonnet",
        "google/gemini-2.5-pro-preview"
      ],
      "transformer": {
        "use": ["openrouter"],
        "google/gemini-2.5-pro-preview": {
          "use": ["openrouter", {"provider": {"only": ["google"]}}]
        }
      }
    },
    {
      "name": "deepseek",
      "api_base_url": "https://api.deepseek.com/chat/completions",
      "api_key": "$DEEPSEEK_API_KEY",
      "models": ["deepseek-chat", "deepseek-reasoner"],
      "transformer": {
        "use": ["deepseek"],
        "deepseek-chat": {
          "use": ["tooluse"]
        }
      }
    },
    {
      "name": "ollama",
      "api_base_url": "http://localhost:11434/v1/chat/completions",
      "api_key": "ollama",
      "models": ["qwen2.5-coder:latest"]
    },
    {
      "name": "gemini",
      "api_base_url": "https://generativelanguage.googleapis.com/v1beta/models/",
      "api_key": "$GEMINI_API_KEY",
      "models": ["gemini-2.5-flash", "gemini-2.5-pro"],
      "transformer": {
        "use": ["gemini"]
      }
    }
  ],

  "Router": {
    "default": "openrouter,anthropic/claude-3.5-sonnet",
    "background": "ollama,qwen2.5-coder:latest",
    "think": "deepseek,deepseek-reasoner",
    "longContext": "openrouter,google/gemini-2.5-pro-preview",
    "longContextThreshold": 60000,
    "webSearch": "openrouter,google/gemini-2.5-flash:online"
  }
}
```

### 项目级配置

**项目配置**：`~/.claude-code-router/projects/{project}/config.json`

**会话配置**：`~/.claude-code-router/projects/{project}/{sessionId}.json`

配置结构：
```json
{
  "Router": {
    "default": "provider,model",
    "background": "provider,model"
  }
}
```

查找优先级：Session Config > Project Config > Global Config

### 自定义路由脚本

配置：
```json
{
  "CUSTOM_ROUTER_PATH": "/path/to/custom-router.js"
}
```

脚本格式：
```javascript
module.exports = async function router(req, config, context) {
  // req: 请求对象
  // config: 全局配置
  // context: { event }

  if (/* 条件 */) {
    return "provider,model";
  }

  return null;  // 使用默认路由
}
```

## 十一、事件系统

**EventEmitter 使用**：
```typescript
const event = new EventEmitter();

// 错误事件
event.emit('onError', request, reply, error);

// 发送事件
event.emit('onSend', request, reply, payload);
```

**用途**：
- 插件间通信
- 监控和日志
- 扩展点

## 十二、日志系统

### 日志文件结构

```
~/.claude-code-router/
├── logs/
│   ├── ccr-20251113180000.log    # 服务器日志（轮转）
│   ├── ccr-20251113170000.log
│   └── ccr-20251113160000.log
├── claude-code-router.log        # 应用日志
└── config.json                   # 配置文件
```

### 日志类型

**1. 服务器日志**
- **位置**：logs/ccr-*.log
- **格式**：pino 结构化 JSON
- **内容**：HTTP 请求、API 调用、服务器事件
- **轮转**：3 文件，50MB，1 天间隔

**2. 应用日志**
- **位置**：claude-code-router.log
- **格式**：文本
- **内容**：路由决策、业务事件
- **轮转**：无固定轮转（依赖服务器日志清理）

### 日志配置

```typescript
// 基于 rotating-file-stream
const loggerConfig = {
  level: "debug",
  stream: createStream(generator, {
    path: HOME_DIR,
    maxFiles: 3,           // 最大文件数
    interval: "1d",        // 轮转间隔
    compress: false,       // 不压缩
    maxSize: "50M"         // 最大文件大小
  })
};
```

### 日志清理

**自动清理**：
- 启动时保留最近 10 个日志文件
- 删除旧日志文件（src/index.ts）

**API 清理**：
- DELETE /api/logs - 清空指定日志文件
- GET /api/logs/files - 列出所有日志文件

## 十三、安全设计

### 认证机制

**API Key 认证**：
```typescript
// src/middleware/auth.ts
function apiKeyAuth(config) {
  return async (req, reply, done) => {
    // 1. 从 Header 读取
    const authHeader = req.headers.authorization;
    const apiKeyHeader = req.headers["x-api-key"];

    // 2. 验证
    if (apiKey !== config.APIKEY) {
      return done(new Error("Invalid API key"));
    }

    done();
  };
}
```

**安全限制**：
- 无 API Key 时强制绑定 127.0.0.1
- Bearer Token 和 x-api-key 双格式支持

### 网络安全

**主机限制**：
```typescript
if (config.HOST && !config.APIKEY) {
  HOST = "127.0.0.1";
  console.warn("⚠️ API key is not set. HOST is forced to 127.0.0.1.");
}
```

### 环境变量安全

**敏感信息管理**：
```json
{
  "api_key": "$OPENAI_API_KEY"
}
```

- 支持引用环境变量
- 避免配置文件中硬编码密钥

## 十四、性能优化

### 高并发支持

**架构优势**：
- Fastify 高性能 HTTP 服务器
- Node.js 异步 I/O
- 流式处理减少内存占用

### 缓存优化

**多级缓存**：
- sessionProjectCache：项目查找缓存
- sessionUsageCache：会话用量缓存
- ImageCache：图像处理结果缓存

**缓存策略**：
- LRU 自动淘汰
- TTL 自动过期
- 负面缓存（null 值）

### Token 优化

**精确计数**：
- tiktoken 精确计算
- 包含所有部分（消息、系统、工具）
- 用于智能路由决策

**模型选择**：
- 避免过度配置
- 自动切换最优模型
- 成本效益平衡

### 流式处理

**优势**：
- 实时响应，减少延迟
- 内存占用低
- 支持大响应

**实现**：
- WHATWG Streams API
- TransformStream 链式处理
- AbortController 取消控制

### 日志优化

**轮转策略**：
- 3 文件限制
- 50MB 大小限制
- 1 天间隔
- 防止磁盘占满

**性能**：
- 异步写入
- 缓冲优化

## 十五、扩展与定制

### 1. Agent 扩展

**步骤**：
1. 实现 IAgent 接口
2. 注册到 AgentsManager
3. 处理工具调用

**示例**：见 src/agents/image.agent.ts

### 2. Transformer 扩展

**步骤**：
1. 创建 Transformer 文件
2. 在配置文件中加载
3. 应用到提供商或模型

**配置**：
```json
{
  "transformers": [
    {
      "path": "/path/to/transformer.js",
      "options": {}
    }
  ]
}
```

### 3. 自定义路由

**脚本**：
```javascript
module.exports = async function router(req, config, context) {
  // 自定义逻辑
  return "provider,model";
}
```

**配置**：
```json
{
  "CUSTOM_ROUTER_PATH": "/path/to/custom-router.js"
}
```

## 十六、测试策略建议

### 现有状态
项目中未见测试文件，建议添加：

### 单元测试

**测试模块**：
- Token 计数算法（src/utils/router.ts）
- Agent 处理逻辑（src/agents/）
- Transformer 转换（@musistudio/llms）
- 工具函数（src/utils/）

**工具**：Jest / Vitest

### 集成测试

**测试场景**：
- 完整请求流程
- Agent 工具调用
- 流式响应处理
- 配置加载和热重载

**工具**：Supertest + Fastify

### 端到端测试

**测试场景**：
- CLI 命令（start, stop, code, model, ui）
- Web UI 交互
- 配置管理

**工具**：Playwright / Cypress

### 性能测试

**测试指标**：
- 并发请求吞吐量
- 内存占用
- 响应延迟
- 缓存命中率

**工具**：Artillery / k6

## 十七、部署与运维

### 部署方式

**本地部署**：
```bash
npm install -g @musistudio/claude-code-router
echo '{"Providers": [...], "Router": {...}}' > ~/.claude-code-router/config.json
ccr start
```

**Docker 部署**：
```bash
docker-compose up -d
```

**GitHub Actions**：
- 参考 README.md GitHub Actions 章节
- 配置 NON_INTERACTIVE_MODE: true

### 监控指标

**关键指标**：
- HTTP 请求量（QPS）
- 平均响应时间
- Token 使用量
- 路由分布（各模型使用频率）
- 错误率
- 缓存命中率

**监控方案**：
- Prometheus + Grafana（需要埋点）
- ELK Stack（日志分析）
- 内置日志系统

### 运维最佳实践

**配置管理**：
- 使用环境变量管理密钥
- 配置版本控制（Git）
- 备份配置文件（自动备份在保存时）

**更新策略**：
- 检查更新：GET /api/update/check
- 执行更新：POST /api/update/perform
- 自动重启：配置热重载

**容量规划**：
- 监控 Token 使用量
- 设置合理的超时时间（API_TIMEOUT_MS）
- 长上下文阈值配置（longContextThreshold）

**故障恢复**：
- PID 文件自动清理
- 优雅停止（SIGTERM 处理）
- 错误隔离（Agent 错误不崩溃）

### 容灾策略

**多实例部署**：
- 负载均衡
- 健康检查
- 自动重启

**配置冗余**：
- 多提供商配置
- 自动降级（Router 兜底）

**数据备份**：
- 配置备份（自动）
- 日志备份（轮转）

## 十八、开发环境搭建

### 环境要求

- Node.js >= 16
- npm / pnpm
- TypeScript 5.x

### 安装步骤

```bash
# 1. 安装依赖
pnpm install

# 2. 配置（可选）
echo '{"Providers": [], "Router": {}}' > ~/.claude-code-router/config.json

# 3. 构建
npm run build

# 4. 启动
ccr start

# 5. 测试
ccr code "Hello World"
```

### 调试

**日志**：
```bash
tail -f ~/.claude-code-router/logs/ccr-*.log
tail -f ~/.claude-code-router/claude-code-router.log
```

**调试模式**：
```json
{
  "LOG": true,
  "LOG_LEVEL": "debug"
}
```

**Node.js 调试**：
```bash
node --inspect-brk dist/cli.js start
```

## 十九、版本历史

**当前版本**：v1.0.66

**关键特性演进**：
- v1.0.40: 状态栏工具
- v1.0.8: GitHub Actions 支持
- ...（需查看 git log）

## 二十、相关资源

- **GitHub**: https://github.com/musistudio/claude-code-router
- **NPM**: @musistudio/claude-code-router
- **文档**: README.md、README_zh.md
- **博客**: blog/ 目录
- **配置样例**: config.example.json
- **自定义路由样例**: custom-router.example.js

---

**文档生成时间**: 2025-11-13
**分析版本**: v1.0.66
**分析人**: Claude Code (Sonnet 4.5)
