# Claude Code Router 项目分析报告

## 一、项目概述

**项目定位**：Claude Code Router 是一个基于 TypeScript 开发的智能 LLM 请求路由系统，作为 Claude Code 的代理层，将请求路由到不同的 LLM 提供商和模型。

**核心目标**：
- 提供灵活、可扩展的模型路由能力
- 保持与原生 Claude Code 的 API 兼容性
- 支持多提供商、多模型的智能切换
- 提供丰富的管理和监控能力

**技术栈**：
- **语言**：TypeScript
- **运行时**：Node.js
- **HTTP 框架**：Fastify + @musistudio/llms
- **构建工具**：esbuild
- **包管理**：pnpm/npm

**版本信息**：v1.0.66

## 二、核心功能

### 1. 多提供商支持
- **支持的提供商**：OpenRouter、DeepSeek、Gemini、Ollama、火山引擎、阿里通义、SiliconFlow、ModelScope、DashScope、AIHubMix 等
- **统一 API**：屏蔽不同提供商的差异，提供一致的接口
- **安全配置**：支持环境变量管理 API Key，避免硬编码敏感信息

### 2. 智能路由系统
- **多维度路由策略**：
  - **默认路由**：默认使用的模型配置
  - **后台任务路由**：使用轻量、低成本的本地模型
  - **思考模式路由**：识别推理任务，使用推理优化模型
  - **长上下文路由**：基于 Token 计数阈值（默认 60K）自动切换
  - **Web 搜索路由**：自动识别搜索工具调用，切换支持在线搜索的模型
- **动态切换**：支持 `/model` 命令实时切换模型
- **自定义路由**：支持 JavaScript 自定义路由脚本实现复杂逻辑
- **项目级配置**：不同项目可使用独立的路由配置

### 3. 请求/响应转换系统（Transformers）
- **15+ 内置转换器**：openrouter、deepseek、gemini、openai、tooluse、reasoning、maxtoken、enhancetool、cleancache、vertex-gemini 等
- **三级应用策略**：
  - **全局转换器**：应用于提供商所有模型
  - **模型特定转换器**：仅作用于特定模型
  - **参数化转换器**：支持传入选项配置
- **自定义扩展**：支持加载外部 Transformer 脚本

### 4. Agent 插件系统
- **可插拔架构**：基于接口的 Agent 设计
- **内置能力**：
  - **Image Agent**：图像分析、缓存管理
  - 更多 Agent 可扩展
- **工具调用**：支持 Agent 工具自动注入和调用
- **流式响应重写**：Agent 可拦截和重写 SSE 流

### 5. 管理与监控
- **CLI 管理工具**：
  - `ccr model`：交互式模型配置
  - 命令：start、stop、restart、status、code、ui
- **Web UI**：浏览器配置管理界面
- **状态监控**：内置状态栏工具（statusline）
- **日志系统**：结构化日志 + 轮转策略

### 6. GitHub Actions 集成
- 支持 CI/CD 自动化环境
- 非交互模式配置（NON_INTERACTIVE_MODE）
- 自动化工作流集成示例

## 三、应用场景

### 1. 成本优化
- 后台任务使用本地 Ollama 模型降低成本
- 常规任务使用性价比高的模型
- 复杂推理任务使用强大的推理模型

### 2. 能力扩展
- 集成不支持的工具能力（如图像分析）
- 通过 Agent 扩展功能边界
- 自定义转换器适配特殊 API

### 3. 性能优化
- 长上下文自动切换高性能模型
- Web 搜索任务自动路由到在线模型
- 流式处理减少响应延迟

### 4. 开发体验
- 统一管理多模型配置
- 实时切换模型无需重启
- 可视化配置界面

## 四、项目优势

1. **模块化设计**：职责清晰，易于维护和测试
2. **插件化架构**：Agents 和 Transformers 提供强大扩展能力
3. **流式处理完整**：完整的 SSE 支持，实时响应体验好
4. **配置灵活**：多级配置 + 自定义路由脚本
5. **监控完善**：日志、状态栏、Web UI 全方位监控
6. **向后兼容**：完全兼容 Claude Code API
7. **开源社区**：活跃的开源项目，持续维护

## 五、部署方式

### 本地部署
```bash
npm install -g @musistudio/claude-code-router
csr start
```

### Docker 部署
```bash
docker-compose up -d
```

### GitHub Actions 集成
- 参考项目 README 中的 workflow 示例
- 配置 `NON_INTERACTIVE_MODE: true`

## 六、配置文件示例

配置文件位置：`~/.claude-code-router/config.json`

```json
{
  "APIKEY": "your-secret-key",
  "LOG": true,
  "API_TIMEOUT_MS": 600000,
  "NON_INTERACTIVE_MODE": false,
  "Providers": [
    {
      "name": "openrouter",
      "api_base_url": "https://openrouter.ai/api/v1/chat/completions",
      "api_key": "$OPENROUTER_API_KEY",
      "models": ["anthropic/claude-3.5-sonnet"],
      "transformer": { "use": ["openrouter"] }
    }
  ],
  "Router": {
    "default": "openrouter,anthropic/claude-3.5-sonnet",
    "background": "ollama,qwen2.5-coder:latest",
    "think": "openrouter,anthropic/claude-3.7-sonnet:thinking",
    "longContext": "openrouter,google/gemini-2.5-pro-preview",
    "longContextThreshold": 60000,
    "webSearch": "openrouter,google/gemini-2.5-flash:online"
  }
}
```

## 七、相关资源

- **GitHub 仓库**：https://github.com/musistudio/claude-code-router
- **NPM 包**：@musistudio/claude-code-router
- **文档**：项目 README.md 和 README_zh.md
- **项目博客**：blog/ 目录下的技术文章
- **赞助支持**：GitHub Sponsors、Ko-fi、支付宝、微信支付

---

**报告生成时间**：2025-11-13
**项目版本**：v1.0.66
