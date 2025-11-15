# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- **Build the project**:
  ```bash
  npm run build
  ```
  Builds the CLI application, UI, and copies necessary assets. Uses esbuild for TypeScript compilation.

- **Start the router server**:
  ```bash
  ccr start
  ```
  Launches the router service listening on the configured port (default: 3456).

- **Stop the router server**:
  ```bash
  ccr stop
  ```
  Gracefully stops the running router service.

- **Check server status**:
  ```bash
  ccr status
  ```
  Displays current service status including PID and URL.

- **Run Claude Code through router**:
  ```bash
  ccr code "<your prompt>"
  ```
  Automatically starts service if not running, then forwards to configured LLM provider.

- **Interactive model management**:
  ```bash
  ccr model
  ```
  CLI interface for managing providers and models without editing JSON.

- **Open Web UI**:
  ```bash
  ccr ui
  ```
  Opens browser-based configuration interface.

- **Release new version**:
  ```bash
  npm run release
  ```
  Builds and publishes to npm (requires permissions).

## Architecture

This is a TypeScript-based Claude Code router that intercepts requests and routes them to different LLM providers based on intelligent rules.

### Core Components

**Request Flow Pipeline** (`src/index.ts`):
1. **Authentication** (`src/middleware/auth.ts`) - API key validation
2. **Agent Processing** (`src/agents/`) - Plugin system for extending capabilities
3. **Router Decision** (`src/utils/router.ts`) - Intelligent model selection
4. **Provider Integration** (`@musistudio/llms`) - Multi-provider support with transformers
5. **Stream Processing** - SSE-based real-time responses with Agent tool integration

**Key Design Patterns**:
- **Fastify Hooks Pipeline**: Authentication → Agent Detection → Router Decision → Response Processing
- **Stream-based Architecture**: TransformStream chain for real-time SSE processing
- **Plugin System**: Agents and Transformers for extensibility
- **LRU Caching**: Session and project-level configuration caching

### Directory Structure

```
src/
├── cli.ts              # CLI entry point, command parsing
├── index.ts            # Server initialization, request pipeline
├── server.ts           # HTTP endpoints, API handlers
├── middleware/
│   └── auth.ts         # API key authentication
├── agents/             # Plugin system for capabilities
│   ├── image.agent.ts  # Image analysis agent
│   ├── type.ts         # Agent interfaces
│   └── index.ts        # Agent manager
└── utils/              # Core utilities
    ├── router.ts       # Token counting, routing logic
    ├── cache.ts        # LRU cache implementations
    ├── modelSelector.ts # CLI model management
    ├── processCheck.ts # PID file management
    ├── SSEParser.transform.ts  # SSE stream parsing
    ├── SSESerializer.transform.ts # SSE serialization
    └── rewriteStream.ts # Stream rewriting for agents
```

### Configuration System

**Primary Config**: `~/.claude-code-router/config.json`
- **Providers**: API endpoints, keys, models
- **Router**: Model selection rules for different scenarios
- **Environment Variables**: `$VAR_NAME` support for secure key management

**Project-Level Config**: `~/.claude-code-router/projects/{project}/config.json`
- Session-specific overrides
- Project-specific routing rules

### Routing Algorithm

**Priority Order** (highest to lowest):
1. Custom router script (`CUSTOM_ROUTER_PATH`)
2. Project/session-specific config
3. Explicit model specification (`/model provider,model`)
4. Long context detection (>60K tokens)
5. Agent model tags (`<CCR-SUBAGENT-MODEL>`)
6. Haiku → background model
7. Web search tool detection
8. Thinking mode
9. Default model

### Stream Processing

**SSE Transform Chain**:
```
ReadableStream → SSEParserTransform → rewriteStream → SSESerializerTransform
```

**Agent Tool Integration**:
- Intercepts `content_block_start` events
- Collects `input_json_delta` for tool parameters
- Executes Agent handlers
- Recursively calls `/v1/messages` with results
- Merges streams seamlessly

### Key Dependencies

- **@musistudio/llms**: Core LLM provider abstraction
- **tiktoken**: Token counting (cl100k_base)
- **lru-cache**: Session and project caching
- **rotating-file-stream**: Log management
- **Fastify**: HTTP server framework
- **esbuild**: Build system

### Development Notes

- **TypeScript**: Full type safety throughout
- **ES Modules**: Modern module system
- **Node.js Streams**: WHATWG Streams API for performance
- **Error Isolation**: Agent errors don't crash the service
- **Security**: 127.0.0.1 binding when no API key
- **Non-Interactive Mode**: CI/CD support

### Important Files

- `src/constants.ts`: Configuration paths and defaults
- `src/utils/router.ts`: Core routing logic and token counting
- `src/index.ts`: Server initialization and request pipeline
- `config.example.json`: Configuration template
- `scripts/build.js`: Build script using esbuild

### Testing Considerations

No test framework is currently configured. When adding tests:
- Consider Fastify's testing utilities
- Mock LLM provider responses
- Test stream processing edge cases
- Validate configuration loading
- Test Agent tool integration

### Common Issues

1. **Service Not Starting**: Check PID file conflicts, port availability
2. **Build Errors**: Ensure UI dependencies installed (`cd ui && npm install`)
3. **Provider Errors**: Verify API keys and endpoints in config
4. **Stream Errors**: Check Agent implementation for proper error handling
5. **Configuration Issues**: Use `ccr model` CLI for interactive setup

### Git Workflow

As noted in the existing CLAUDE.md: **无论如何你都不能自动提交git** (Never auto-commit git changes)

This is a security measure to prevent accidental commits of sensitive configuration or API keys.