# Model Context Protocol (MCP) — Complete Setup Guide

## Table of Contents

1. [What is MCP?](#1-what-is-mcp)
2. [Architecture Overview](#2-architecture-overview)
3. [Prerequisites](#3-prerequisites)
4. [Installation](#4-installation)
5. [MCP Server Types](#5-mcp-server-types)
6. [Configuring MCP in Claude Code](#6-configuring-mcp-in-claude-code)
7. [Configuring MCP in Claude Desktop](#7-configuring-mcp-in-claude-desktop)
8. [Built-in MCP Servers (Quick Start)](#8-built-in-mcp-servers-quick-start)
9. [Building a Custom MCP Server](#9-building-a-custom-mcp-server)
10. [Tools, Resources, and Prompts](#10-tools-resources-and-prompts)
11. [Authentication & Security](#11-authentication--security)
12. [Debugging & Troubleshooting](#12-debugging--troubleshooting)
13. [Production Deployment](#13-production-deployment)
14. [Common Patterns & Best Practices](#14-common-patterns--best-practices)

---

## 1. What is MCP?

**Model Context Protocol (MCP)** is an open standard by Anthropic that lets AI models (like Claude) connect to external tools, data sources, and services in a structured, secure way.

Think of MCP as a USB-C port for AI: any host (Claude Code, Claude Desktop, custom agents) can plug into any MCP server (databases, file systems, APIs, SaaS tools) without custom glue code.

### Core concepts

| Concept | Description |
|---|---|
| **Host** | The application running the AI model (e.g., Claude Code, Claude Desktop) |
| **Client** | The MCP client embedded in the host that manages connections |
| **Server** | A process that exposes tools/resources/prompts to the host |
| **Transport** | How the client and server communicate (stdio, SSE, HTTP) |

---

## 2. Architecture Overview

```
┌──────────────────────────────────────────────────┐
│                   HOST APPLICATION                │
│  ┌────────────────────────────────────────────┐  │
│  │              MCP Client                    │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐ │  │
│  │  │ Server 1 │  │ Server 2 │  │ Server N │ │  │
│  │  │ (stdio)  │  │  (SSE)   │  │ (HTTP)   │ │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘ │  │
│  └───────┼─────────────┼─────────────┼────────┘  │
└──────────┼─────────────┼─────────────┼────────────┘
           │             │             │
     ┌─────▼──┐    ┌─────▼──┐   ┌─────▼──┐
     │ File   │    │Postgres│   │Slack   │
     │ System │    │Database│   │  API   │
     └────────┘    └────────┘   └────────┘
```

**Communication flow:**
1. Host sends a request (e.g., "call tool `read_file`")
2. MCP client routes it to the correct server
3. Server executes the action against the real system
4. Server returns structured JSON back to the model

---

## 3. Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Node.js | ≥ 18.x | Required for most MCP servers |
| Python | ≥ 3.10 | Required for Python-based servers |
| Claude Code CLI | Latest | `npm install -g @anthropic-ai/claude-code` |
| Claude Desktop | Latest | Optional; good for local testing |

Check your versions:

```bash
node --version
python3 --version
claude --version
```

---

## 4. Installation

### Install the MCP SDK

**TypeScript / Node.js:**

```bash
npm install @modelcontextprotocol/sdk
```

**Python:**

```bash
pip install mcp
```

### Install Claude Code (if not already installed)

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:

```bash
claude --version
```

---

## 5. MCP Server Types

MCP servers expose three primitives:

### 5.1 Tools

Functions the AI can call. The model decides when to call a tool based on context.

```json
{
  "name": "get_weather",
  "description": "Get current weather for a city",
  "inputSchema": {
    "type": "object",
    "properties": {
      "city": { "type": "string" }
    },
    "required": ["city"]
  }
}
```

### 5.2 Resources

Data the AI can read (like files, records, feeds). Resources are pulled by URI.

```
file:///home/user/data.csv
postgres://localhost/mydb/users/42
```

### 5.3 Prompts

Reusable prompt templates that can be listed and invoked by the user or model.

---

## 6. Configuring MCP in Claude Code

MCP servers are configured in a JSON settings file. Claude Code supports three scopes:

| Scope | File location | Who sees it |
|---|---|---|
| **Local** (project) | `.claude/settings.json` | Only you, this project |
| **Project** (shared) | `.claude/settings.json` (committed) | All team members |
| **Global** (user) | `~/.claude/settings.json` | You, all projects |

### 6.1 Adding a server via CLI (recommended)

```bash
# Add a local server (stdio transport)
claude mcp add my-server -- node /path/to/server.js

# Add a global server
claude mcp add --global my-server -- node /path/to/server.js

# Add an SSE server
claude mcp add --transport sse my-server https://my-server.example.com/sse

# Add a server with environment variables
claude mcp add db-server -e DB_URL=postgres://localhost/mydb -- node server.js
```

### 6.2 Manual configuration

Edit `.claude/settings.json`:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"],
      "env": {}
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_URL": "postgresql://user:pass@localhost:5432/mydb"
      }
    },
    "my-api-server": {
      "transport": "sse",
      "url": "https://api.example.com/mcp/sse",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### 6.3 Useful Claude Code MCP commands

```bash
# List all configured servers
claude mcp list

# Show details for a specific server
claude mcp get my-server

# Remove a server
claude mcp remove my-server

# Reset a server to its default (project-scoped) settings
claude mcp reset-project-choice my-server
```

---

## 7. Configuring MCP in Claude Desktop

### Location of config file

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

### Example config

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/yourname/Desktop"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxxxxxxxxxx"
      }
    },
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "OPENAPI_MCP_HEADERS": "{\"Authorization\": \"Bearer ntn_xxxx\", \"Notion-Version\": \"2022-06-28\"}"
      }
    }
  }
}
```

After editing, **restart Claude Desktop** for changes to take effect.

---

## 8. Built-in MCP Servers (Quick Start)

These official servers are published to npm and need no custom code.

### 8.1 Filesystem

```bash
npx @modelcontextprotocol/server-filesystem /path/to/allowed/directory
```

Gives the model read/write access to files within the specified directory.

### 8.2 PostgreSQL

```bash
POSTGRES_URL=postgresql://user:pass@localhost/db \
  npx @modelcontextprotocol/server-postgres
```

Exposes `query`, `list_tables`, `describe_table` tools.

### 8.3 GitHub

```bash
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_xxx \
  npx @modelcontextprotocol/server-github
```

Exposes tools for repos, issues, PRs, and code search.

### 8.4 Brave Search

```bash
BRAVE_API_KEY=your_key \
  npx @modelcontextprotocol/server-brave-search
```

Exposes web and local search tools.

### 8.5 SQLite

```bash
npx @modelcontextprotocol/server-sqlite /path/to/database.db
```

### 8.6 Memory (Knowledge Graph)

```bash
npx @modelcontextprotocol/server-memory
```

Persistent in-memory knowledge graph for storing entities and relations across conversations.

---

## 9. Building a Custom MCP Server

### 9.1 TypeScript server (recommended for production)

```bash
mkdir my-mcp-server && cd my-mcp-server
npm init -y
npm install @modelcontextprotocol/sdk zod
npm install -D typescript @types/node
```

**`src/index.ts`:**

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({
  name: "my-custom-server",
  version: "1.0.0",
});

// --- Register a Tool ---
server.tool(
  "calculate_sum",
  "Add two numbers together",
  {
    a: z.number().describe("First number"),
    b: z.number().describe("Second number"),
  },
  async ({ a, b }) => ({
    content: [
      {
        type: "text",
        text: `The sum of ${a} and ${b} is ${a + b}`,
      },
    ],
  })
);

// --- Register a Resource ---
server.resource(
  "config://app",
  "Application configuration",
  async (uri) => ({
    contents: [
      {
        uri: uri.href,
        text: JSON.stringify({ version: "1.0", env: "production" }),
        mimeType: "application/json",
      },
    ],
  })
);

// --- Register a Prompt ---
server.prompt(
  "summarize",
  "Summarize a piece of text",
  {
    text: z.string().describe("Text to summarize"),
  },
  ({ text }) => ({
    messages: [
      {
        role: "user",
        content: {
          type: "text",
          text: `Please summarize the following:\n\n${text}`,
        },
      },
    ],
  })
);

// --- Start the server ---
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("MCP server running on stdio");
}

main().catch((err) => {
  console.error("Fatal error:", err);
  process.exit(1);
});
```

**`tsconfig.json`:**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "./build",
    "rootDir": "./src",
    "strict": true
  }
}
```

**`package.json` (add these):**

```json
{
  "type": "module",
  "bin": { "my-mcp-server": "./build/index.js" },
  "scripts": {
    "build": "tsc",
    "start": "node build/index.js"
  }
}
```

**Build and register:**

```bash
npm run build
claude mcp add my-custom-server -- node /absolute/path/to/build/index.js
```

---

### 9.2 Python server

```bash
pip install mcp
```

**`server.py`:**

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("my-python-server")

@mcp.tool()
def get_word_count(text: str) -> str:
    """Count words in a string."""
    count = len(text.split())
    return f"Word count: {count}"

@mcp.resource("data://sample")
def get_sample_data() -> str:
    """Returns sample JSON data."""
    return '{"key": "value", "count": 42}'

@mcp.prompt()
def analyze_prompt(topic: str) -> str:
    """Generate an analysis prompt for a topic."""
    return f"Provide a detailed analysis of: {topic}"

if __name__ == "__main__":
    mcp.run()
```

**Register:**

```bash
claude mcp add my-python-server -- python3 /absolute/path/to/server.py
```

---

### 9.3 HTTP / SSE transport (remote server)

For remote servers, use Server-Sent Events (SSE) or Streamable HTTP transport.

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { SSEServerTransport } from "@modelcontextprotocol/sdk/server/sse.js";
import express from "express";

const app = express();
const server = new McpServer({ name: "remote-server", version: "1.0.0" });

// ... register tools/resources ...

app.get("/sse", async (req, res) => {
  const transport = new SSEServerTransport("/messages", res);
  await server.connect(transport);
});

app.post("/messages", express.json(), async (req, res) => {
  // handle incoming messages
});

app.listen(3000);
```

Register in Claude Code:

```bash
claude mcp add --transport sse remote-server https://your-server.com/sse
```

---

## 10. Tools, Resources, and Prompts

### 10.1 Tool design guidelines

- **One action per tool** — keep tools focused and atomic
- **Descriptive names** — use `verb_noun` format (e.g., `create_ticket`, `search_files`)
- **Clear descriptions** — the model reads the description to decide when to call the tool
- **Return structured errors** — use `isError: true` in content for failures

```typescript
// Good error return
return {
  content: [{ type: "text", text: `Error: file not found at ${path}` }],
  isError: true,
};
```

### 10.2 Resource URI patterns

| Pattern | Example |
|---|---|
| File-like | `file:///home/user/notes.txt` |
| Database record | `postgres://localhost/mydb/users/42` |
| API endpoint | `https://api.example.com/products/123` |
| Custom scheme | `myapp://config/production` |

### 10.3 Input validation with Zod (TypeScript)

```typescript
import { z } from "zod";

server.tool(
  "create_user",
  "Create a new user account",
  {
    email: z.string().email().describe("User email address"),
    role: z.enum(["admin", "user", "viewer"]).default("user"),
    age: z.number().int().min(18).max(120).optional(),
  },
  async ({ email, role, age }) => {
    // input is already validated and typed
  }
);
```

---

## 11. Authentication & Security

### 11.1 Environment variables (preferred)

Never hard-code secrets. Use environment variables in the MCP config:

```json
{
  "mcpServers": {
    "my-api": {
      "command": "node",
      "args": ["server.js"],
      "env": {
        "API_KEY": "${MY_API_KEY}",
        "DB_PASSWORD": "${DB_PASSWORD}"
      }
    }
  }
}
```

Set them in your shell profile (`~/.bashrc`, `~/.zshrc`):

```bash
export MY_API_KEY="sk-..."
export DB_PASSWORD="secret"
```

### 11.2 OAuth 2.0 (for remote HTTP servers)

The MCP spec supports OAuth 2.0 for remote server authentication. The server advertises an authorization URL; the client handles the token exchange.

```typescript
// In your HTTP MCP server:
app.get("/.well-known/oauth-authorization-server", (req, res) => {
  res.json({
    authorization_endpoint: "https://auth.example.com/authorize",
    token_endpoint: "https://auth.example.com/token",
  });
});
```

### 11.3 Trust levels in Claude Code

Claude Code enforces three trust tiers for MCP tools:

| Tier | Who | Permissions |
|---|---|---|
| **Local** | You only | Full trust, auto-approved |
| **Project** | Team (committed) | Requires explicit approval |
| **Remote** | Unknown third party | Sandboxed, minimal trust |

You can pre-approve tools in `.claude/settings.json`:

```json
{
  "allowedTools": [
    "mcp__my-server__read_file",
    "mcp__my-server__search"
  ]
}
```

### 11.4 Security checklist

- [ ] Never commit API keys or secrets to source control
- [ ] Use the minimum required permissions for each server
- [ ] Restrict filesystem servers to specific directories only
- [ ] Validate and sanitize all user input in custom tools
- [ ] Use HTTPS for all remote MCP endpoints
- [ ] Rotate credentials regularly

---

## 12. Debugging & Troubleshooting

### 12.1 MCP Inspector (recommended)

The official debugging tool for MCP servers:

```bash
npx @modelcontextprotocol/inspector node /path/to/server.js
```

Open `http://localhost:5173` to interactively test tools and inspect messages.

### 12.2 Enable debug logging in Claude Code

```bash
# Run Claude Code with verbose MCP logging
claude --mcp-debug

# Or set the environment variable
MCP_DEBUG=true claude
```

### 12.3 Server logs

Since stdio servers write to stderr, check logs like this:

```bash
node server.js 2>server.log
tail -f server.log
```

### 12.4 Common errors and fixes

| Error | Likely cause | Fix |
|---|---|---|
| `Server not found` | Wrong path in config | Use absolute paths only |
| `Tool call timed out` | Server hanging | Add timeout handling; check for blocking operations |
| `Connection refused` | SSE server not running | Start the server before launching Claude |
| `Spawn ENOENT` | Command not found | Ensure `node`/`python3` is in PATH; use full paths |
| `Schema validation error` | Wrong input types | Check Zod schema matches what model sends |
| `Permission denied` | Filesystem restrictions | Check directory permissions; verify allowed paths |

### 12.5 Test a server manually with JSON-RPC

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | node server.js
```

---

## 13. Production Deployment

### 13.1 Running as a system service (Linux — systemd)

Create `/etc/systemd/system/mcp-server.service`:

```ini
[Unit]
Description=My MCP Server
After=network.target

[Service]
Type=simple
User=mcp
WorkingDirectory=/opt/mcp-server
ExecStart=/usr/bin/node /opt/mcp-server/build/index.js
Restart=always
RestartSec=10
Environment=NODE_ENV=production
EnvironmentFile=/opt/mcp-server/.env

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable mcp-server
sudo systemctl start mcp-server
sudo systemctl status mcp-server
```

### 13.2 Docker deployment

**`Dockerfile`:**

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY build/ ./build/
EXPOSE 3000
CMD ["node", "build/index.js"]
```

**`docker-compose.yml`:**

```yaml
version: "3.9"
services:
  mcp-server:
    build: .
    ports:
      - "3000:3000"
    environment:
      - API_KEY=${API_KEY}
      - DB_URL=${DB_URL}
    restart: unless-stopped
```

### 13.3 Health checks

Add a health endpoint to HTTP servers:

```typescript
app.get("/health", (req, res) => {
  res.json({ status: "ok", version: "1.0.0", uptime: process.uptime() });
});
```

---

## 14. Common Patterns & Best Practices

### 14.1 Database integration pattern

```typescript
import { Pool } from "pg";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });

server.tool("query_users", "Search users by name", {
  name: z.string().min(1),
}, async ({ name }) => {
  const result = await pool.query(
    "SELECT id, name, email FROM users WHERE name ILIKE $1 LIMIT 20",
    [`%${name}%`]
  );
  return {
    content: [{
      type: "text",
      text: JSON.stringify(result.rows, null, 2),
    }],
  };
});
```

### 14.2 REST API wrapper pattern

```typescript
server.tool("get_github_issues", "List open issues for a repo", {
  owner: z.string(),
  repo: z.string(),
}, async ({ owner, repo }) => {
  const res = await fetch(
    `https://api.github.com/repos/${owner}/${repo}/issues?state=open`,
    { headers: { Authorization: `Bearer ${process.env.GITHUB_TOKEN}` } }
  );
  if (!res.ok) {
    return {
      content: [{ type: "text", text: `GitHub API error: ${res.status}` }],
      isError: true,
    };
  }
  const issues = await res.json();
  return {
    content: [{ type: "text", text: JSON.stringify(issues, null, 2) }],
  };
});
```

### 14.3 Caching pattern

```typescript
const cache = new Map<string, { data: unknown; expiry: number }>();

function withCache<T>(key: string, ttlMs: number, fn: () => Promise<T>) {
  return async (): Promise<T> => {
    const cached = cache.get(key);
    if (cached && Date.now() < cached.expiry) return cached.data as T;
    const data = await fn();
    cache.set(key, { data, expiry: Date.now() + ttlMs });
    return data;
  };
}
```

### 14.4 Multi-server architecture

Split concerns across servers:

```json
{
  "mcpServers": {
    "data":    { "command": "node", "args": ["servers/data/index.js"] },
    "comms":   { "command": "node", "args": ["servers/comms/index.js"] },
    "storage": { "command": "node", "args": ["servers/storage/index.js"] }
  }
}
```

### 14.5 Checklist before going live

- [ ] All secrets are in environment variables, not config files
- [ ] Input validation on every tool
- [ ] Error responses include helpful messages (not stack traces)
- [ ] Tools have clear, accurate descriptions for the model
- [ ] Server tested with MCP Inspector
- [ ] Health check endpoint added (HTTP servers)
- [ ] Logging in place; no sensitive data in logs
- [ ] Server restarts automatically on crash
- [ ] `.claude/settings.json` committed with correct server definitions
- [ ] Team members documented on how to set their `.env` variables

---

## Quick Reference

### MCP server config fields

| Field | Type | Required | Description |
|---|---|---|---|
| `command` | string | Yes (stdio) | Executable to run |
| `args` | string[] | No | Arguments to pass |
| `env` | object | No | Environment variables |
| `transport` | `"sse"` | No | Use SSE instead of stdio |
| `url` | string | Yes (SSE) | SSE endpoint URL |
| `headers` | object | No | HTTP headers (SSE only) |

### Tool response shape

```typescript
{
  content: Array<
    | { type: "text"; text: string }
    | { type: "image"; data: string; mimeType: string }
    | { type: "resource"; resource: { uri: string; text?: string } }
  >;
  isError?: boolean;
}
```

### Useful links

- Official MCP docs: https://modelcontextprotocol.io
- MCP SDK (TypeScript): https://github.com/modelcontextprotocol/typescript-sdk
- MCP SDK (Python): https://github.com/modelcontextprotocol/python-sdk
- Official server examples: https://github.com/modelcontextprotocol/servers
- MCP Inspector: https://github.com/modelcontextprotocol/inspector
