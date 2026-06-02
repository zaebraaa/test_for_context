# Claude Code 进阶教程 — DeepSeek V4 Pro 完整指南

> **适用环境**: Claude Code + DeepSeek V4 Pro [1M] API  
> **更新日期**: 2026-06-02  
> **适用读者**: 已掌握 Claude Code 基础操作，希望深入掌握高级工作流、多代理编排、Hooks 系统，以及将 DeepSeek V4 Pro 作为后端的开发者/架构师

---

## 目录

1. [环境配置：DeepSeek V4 Pro 接入 Claude Code](#1-环境配置deepseek-v4-pro-接入-claude-code)
2. [CLAUDE.md 持久化记忆系统](#2-claudemd-持久化记忆系统)
3. [Hooks 系统：全生命周期钩子](#3-hooks-系统全生命周期钩子)
4. [MCP 扩展协议配置](#4-mcp-扩展协议配置)
5. [权限与安全体系](#5-权限与安全体系)
6. [Skills & 自定义 Slash Commands](#6-skills--自定义-slash-commands)
7. [自定义子代理 (Sub-agents)](#7-自定义子代理-sub-agents)
8. [多代理工作流编排](#8-多代理工作流编排)
9. [Workflow 脚本引擎（工作流编排）](#9-workflow-脚本引擎)
10. [Headless 模式 & SDK 编程化调用](#10-headless-模式--sdk-编程化调用)
11. [CI/CD 与自动化集成](#11-cicd-与自动化集成)
12. [DeepSeek V4 Pro API 进阶指南](#12-deepseek-v4-pro-api-进阶指南)
13. [性能优化与踩坑指南](#13-性能优化与踩坑指南)

---

## 1. 环境配置：DeepSeek V4 Pro 接入 Claude Code

### 1.1 核心原理

DeepSeek 官方 API 提供了 **Anthropic 兼容层**（`https://api.deepseek.com/anthropic`），Claude Code 可以通过设置环境变量，将请求路由到 DeepSeek V4 Pro，而无需修改 Claude Code 本身。

### 1.2 Windows PowerShell 配置（推荐零依赖方案）

```powershell
# === DeepSeek V4 Pro 接入 Claude Code 完整配置 ===

# 核心三项（必填）
$env:DEEPSEEK_API_KEY = "sk-xxxxxxxxxxxxxxxxxxxxxxxx"
$env:ANTHROPIC_BASE_URL = "https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN = $env:DEEPSEEK_API_KEY

# 模型映射（必填）
$env:ANTHROPIC_MODEL = "deepseek-v4-pro[1m]"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL = "deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL = "deepseek-v4-pro"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "deepseek-v4-flash"

# 子代理模型（推荐）
$env:CLAUDE_CODE_SUBAGENT_MODEL = "deepseek-v4-pro"

# 推理强度（推荐 max）
$env:CLAUDE_CODE_EFFORT_LEVEL = "max"

# 禁用不必要的流量（节省成本）
$env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
$env:CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK = "1"

# 超时设置（1M 上下文推理需要更长超时）
$env:API_TIMEOUT_MS = "600000"
```

### 1.3 配置项速查表

| 环境变量 | 必填 | 说明 |
|----------|------|------|
| `ANTHROPIC_BASE_URL` | ✅ | API 端点，必须为 `https://api.deepseek.com/anthropic` |
| `ANTHROPIC_AUTH_TOKEN` | ✅ | 鉴权令牌，值同 `DEEPSEEK_API_KEY` |
| `ANTHROPIC_MODEL` | ✅ | 模型名，`[1m]` 后缀开启百万上下文 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | 推荐 | Fast/默认模式使用 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | 推荐 | Opus/最强推理模式使用 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | 推荐 | Haiku/轻量任务使用 flash |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 推荐 | 子代理模型 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 推荐 | 推理强度：`max` |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 推荐 | 设为 `1` |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | 推荐 | 设为 `1` |
| `API_TIMEOUT_MS` | 推荐 | 超时毫秒数，建议 600000 |

### 1.4 模型映射关系

| Claude Code 角色 | DeepSeek 后端 | 场景 |
|:---|:---|:---|
| Opus（最强） | `deepseek-v4-pro` | 重度推理 / 架构设计 / 代码审查 |
| Sonnet（默认） | `deepseek-v4-pro` | 日常编码 / 对话 |
| Haiku（轻量） | `deepseek-v4-flash` | 简单搜索 / 快速格式化 |
| Sub-agents | `deepseek-v4-pro` | 所有子代理任务 |

### 1.5 使用 CC Switch 可视化配置（可选）

1. 从 [CC Switch Releases](https://github.com/farion1231/cc-switch/releases) 下载安装包
2. 打开 CC Switch → 「添加新供应商」→ 选择 **DeepSeek**
3. 模型字段填写 `deepseek-v4-pro[1m]`
4. 确保 DeepSeek 状态为 **Enabled**

> ⚠️ **注意**: 如果使用 CC Switch 的本地路由/代理模式，模型名**不要加 `[1m]` 后缀**

---

## 2. CLAUDE.md 持久化记忆系统

### 2.1 三级架构

| 层级 | 位置 | 作用域 | Git |
|------|------|--------|-----|
| 用户级 | `~/.claude/CLAUDE.md` | 所有项目 | 不提交 |
| 项目级 | `./CLAUDE.md` | 当前项目 | ✅ 提交 |
| 目录级 | `./subdir/CLAUDE.md` | 子模块覆盖 | ✅ 提交 |

### 2.2 CLAUDE.md 黄金模板

```markdown
# 项目名称

## 技术栈与架构
- 前端: React 19 + TypeScript + Tailwind
- 后端: FastAPI + PostgreSQL + Redis
- 关键目录: `src/pages/`, `src/components/`, `src/api/`

## 编码规范
- 使用函数式组件 + Hooks
- API 调用统一走 `src/api/client.ts`
- 格式化: Prettier；检查: ESLint
- 提交信息遵循 Conventional Commits

## 常用命令
- `npm run dev` — 启动开发服务器
- `npm test -- --coverage` — 运行测试
- `npx eslint .` — 代码检查

## 约束条件（Claude 必须遵守）
- **绝不**提交 `.env` 文件
- 新路由必须添加 Error Boundary
- API 响应格式统一为 `{ data, error }`
- 文件命名: kebab-case；组件命名: PascalCase
```

### 2.3 实战技巧

- **错误即文档**: 每次 Claude 犯错后，说 "Update CLAUDE.md so you don't make that error again"
- **保持精简**: CLAUDE.md 会被经常加载到上下文中，控制长度在合理范围
- **分层策略**: 全局放个人偏好（如中文回复），项目级放团队规范

---

## 3. Hooks 系统：全生命周期钩子

### 3.1 生命周期事件

```
SessionStart → UserPromptSubmit → PreToolUse → [PermissionRequest] →
Tool Execution → PostToolUse / PostToolUseFailure → Stop → SessionEnd
```

### 3.2 事件速查表

| 事件 | 可拦截？ | 典型用途 |
|------|----------|----------|
| **PreToolUse** | ✅ 是 | 阻止危险操作、修改工具输入 |
| **PostToolUse** | ❌ 否 | 自动格式化、Lint、日志 |
| **PostToolUseFailure** | ❌ 否 | 发送告警通知 |
| **UserPromptSubmit** | ✅ 是 | 过滤敏感信息、注入上下文 |
| **SessionStart** | ❌ 否 | 加载项目上下文 |
| **Stop / SubagentStop** | ❌ 否 | 最终质量检查 |
| **PreCompact** | ❌ 否 | 压缩前保存状态 |

### 3.3 配置结构

Hooks 定义在 `.claude/settings.json` 中，支持三层作用域：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/bash-guard.py",
            "timeout": 5000
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"$CLAUDE_TOOL_INPUT_FILE_PATH\"",
            "timeout": 10000
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "npx eslint . --format json"
          }
        ]
      }
    ]
  }
}
```

### 3.4 退出码规约

| 退出码 | PreToolUse | PostToolUse |
|--------|------------|-------------|
| **0** | 允许执行 | 信息性（无影响） |
| **2** | **阻止执行** | 信息性（无法阻止） |
| 其他非零 | 警告（记录，继续） | 警告（记录，继续） |

### 3.5 Hooks 环境变量

| 变量 | 说明 |
|------|------|
| `CLAUDE_PROJECT_DIR` | 项目根目录 |
| `CLAUDE_TOOL_NAME` | 工具名称 (Bash/Write/Edit/...) |
| `CLAUDE_TOOL_INPUT_FILE_PATH` | 文件路径 (Write/Edit) |
| `CLAUDE_TOOL_INPUT_COMMAND` | Shell 命令 (Bash) |

### 3.6 结构化 JSON 输出（进阶）

Hooks 可以通过 stdout 输出 JSON 实现更精细的控制：

**PreToolUse — 决策控制**:
```json
{
  "hookEventName": "PreToolUse",
  "permissionDecision": "deny",
  "permissionDecisionReason": "Blocked: rm -rf detected in command"
}
```

**PostToolUse — 上下文注入**:
```json
{
  "hookEventName": "PostToolUse",
  "additionalContext": "File formatted. 3 style violations fixed."
}
```

### 3.7 实战示例

#### 拦截危险 Bash 命令
```json
{
  "PreToolUse": [
    {
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "python3 -c \"import json, sys; d=json.load(sys.stdin); cmd=d.get('tool_input',{}).get('command',''); dangerous=['rm -rf',':(){','DROP DATABASE','> /dev/sda']; sys.exit(2 if any(x in cmd for x in dangerous) else 0)\""
      }]
    }
  ]
}
```

#### 保护敏感文件
```json
{
  "PreToolUse": [
    {
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "python3 -c \"import json, sys; d=json.load(sys.stdin); p=d.get('tool_input',{}).get('file_path',''); sys.exit(2 if '.env' in p or 'credentials' in p else 0)\""
      }]
    }
  ]
}
```

#### 提交前自动运行测试
```json
{
  "PreToolUse": [
    {
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "sh -c 'echo \"$CLAUDE_TOOL_INPUT_COMMAND\" | grep -q \"git commit\" && npx jest --bail || true'"
      }]
    }
  ]
}
```

---

## 4. MCP 扩展协议配置

### 4.1 MCP 是什么

Model Context Protocol (MCP) 让 Claude Code 连接外部工具和服务（数据库、API、Figma、GitHub、Slack 等）。

### 4.2 管理命令

```bash
# 添加 HTTP 类型 MCP 服务器
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
claude mcp add --transport http notion https://mcp.notion.com/mcp

# 添加 stdio 类型（本地进程）
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub --dsn "postgresql://..."

# 管理
claude mcp list                    # 列出所有 MCP 服务器
claude mcp get <name>              # 查看详情
claude mcp remove <name>           # 移除

# 作用域
--scope user      # ~/.claude.json (跨项目)
--scope project   # .mcp.json (团队共享)
--scope local     # 仅本地 (默认)
```

### 4.3 .mcp.json 配置示例

```json
{
  "mcpServers": {
    "postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
    },
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    },
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    }
  }
}
```

### 4.4 ⚠️ 常见陷阱

> **`mcpServers` 写在 `settings.json` 中会静默忽略！** MCP 配置只能放在 `.mcp.json`（项目级）或通过 `claude mcp add` 命令添加。

---

## 5. 权限与安全体系

### 5.1 权限模式

| 模式 | 说明 |
|------|------|
| **ask** | 每次提示确认（默认） |
| **allow** | 无须确认，直接执行 |
| **deny** | 完全阻止 |
| **auto** | AI 自动判断（安全操作自动批准） |

### 5.2 精细化权限配置 (`.claude/settings.json`)

```json
{
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(npm run:*)",
      "Bash(npx:*:--help)",
      "Edit(src/**)",
      "Read(.claude/**)",
      "mcp__github"
    ],
    "deny": [
      "Read(.env*)",
      "Read(**/credentials*)",
      "Bash(rm -rf:*)",
      "Bash(sudo:*)",
      "Bash(curl:*)"
    ],
    "additionalDirectories": ["../shared-lib/"]
  }
}
```

### 5.3 Sandbox 沙箱模式

```bash
/sandbox    # 启用沙箱模式（Bash 在隔离的文件系统/网络环境执行）
```

### 5.4 配置层级与优先级

| 层级 | 位置 | 可覆盖？ |
|------|------|----------|
| 企业托管 | `/etc/claude-code/managed-settings.json` | ❌ 不可覆盖 |
| CLI 参数 | 命令行 flag | ✅ 最高优先级 |
| 本地项目 | `.claude/settings.local.json` (gitignored) | ✅ |
| 团队项目 | `.claude/settings.json` (提交 git) | ✅ |
| 用户全局 | `~/.claude/settings.json` | ✅ |

---

## 6. Skills & 自定义 Slash Commands

### 6.1 Skills vs Commands

| 特性 | Commands（旧） | Skills（新，推荐） |
|------|---------------|-------------------|
| 文件结构 | 单个 `.md` | 目录 + `SKILL.md` + 资源 |
| 自动触发 | ❌ | ✅ 通过自然语言 |
| 上下文注入 | 基础变量 | `!command` 预处理 |
| 子代理隔离 | ❌ | ✅ `context: fork` |
| 工具白名单 | ❌ | ✅ `allowed-tools` |

### 6.2 Skill 目录结构

```
.claude/
└── skills/
    └── deploy-to-prod/
        ├── SKILL.md              # 入口（必需）
        ├── scripts/
        │   └── health-check.sh   # 可执行脚本
        ├── references/
        │   └── env-guide.md      # 参考文档
        └── templates/
            └── pr-template.md    # 输出模板
```

### 6.3 SKILL.md 完整示例

```markdown
---
name: pr-review
description: Comprehensive PR review — checks security, performance, and code conventions. Invoke when reviewing pull requests.
user-invocable: true
disable-model-invocation: false
argument-hint: [pr-url]
allowed-tools: [Read, Grep, Bash(git:*), WebFetch]
model: sonnet
context: fork
---

# PR Review Skill

## Current State
Branch: !git branch --show-current
PR Diff: !gh pr view $ARGUMENTS --json title,body,files

## Instructions

1. Read the PR diff using: `gh pr diff $ARGUMENTS`
2. Check for these issues in priority order:
   - **Critical**: SQL injection, XSS, auth bypass, leaked secrets
   - **Warning**: missing error handling, N+1 queries, race conditions
   - **Suggestion**: dead code, overly complex logic, naming issues

3. Output format:
```markdown
## PR Review: [title]

### Critical Issues
- (file:line) Description — Suggested fix

### Warnings
- (file:line) Description

### Suggestions
- (file:line) Description
```
```

### 6.4 `!command` 语法（杀手级特性）

在 SKILL.md 中，`!command` 会在 prompt 送交 LLM **之前**执行 shell 命令，将输出注入上下文：

```markdown
## 项目状态
当前分支: !git branch --show-current
工作区状态: !git status --short
最近提交: !git log -3 --oneline
变更文件: !git diff --stat HEAD~5

请基于以上上下文审核代码。
```

### 6.5 参数变量

```markdown
$ARGUMENTS     # 斜杠命令后的所有文本
$1, $2, $3     # 位置参数
${CLAUDE_SKILL_DIR}  # Skill 目录路径
```

### 6.6 Skill 调用模式

| 模式 | Frontmatter 配置 | 使用场景 |
|------|-----------------|----------|
| 自动触发 | `disable-model-invocation: false` + 好描述 | 常见任务 |
| 手动调用 | `disable-model-invocation: true` + `user-invocable: true` | 重量操作 |
| 隔离子代理 | `context: fork` | 大上下文/独立任务 |

---

## 7. 自定义子代理 (Sub-agents)

### 7.1 内置子代理类型

| 类型 | 用途 |
|------|------|
| **Explore** | 快速只读文件发现（搜索、索引） |
| **Plan** | 架构决策和实现规划 |
| **General-purpose** | 复杂多步骤任务 |
| **Bash** | Git 操作、构建、测试 |
| **claude-code-guide** | Claude Code 功能问答 |

### 7.2 自定义代理定义

文件位置：`.claude/agents/<name>.md`

```markdown
# .claude/agents/code-quality-review.md

You are a code quality reviewer. Evaluate the provided code against:

## Priority Levels
- **Critical**: Security vulnerabilities, data loss risks, broken functionality
- **Warning**: Performance issues, maintainability concerns, anti-patterns
- **Suggestion**: Style improvements, minor optimizations

## 检查清单
1. [ ] 无硬编码密钥或凭据
2. [ ] 错误处理覆盖边缘情况
3. [ ] 无 N+1 查询模式
4. [ ] 合理使用缓存
5. [ ] 类型安全

提供带文件名、行号和严重级别的发现结果。
```

### 7.3 工作树隔离 (Worktree)

```bash
# 在隔离的 git worktree 中启动
claude --worktree
claude --worktree my_worktree

# 批量并行迁移
/batch
```

工作树隔离适用于大量的并行文件修改，每个子代理在自己的隔离环境中工作。

---

## 8. 多代理工作流编排

### 8.1 并行子代理调用

Claude Code 自动将复杂任务分解为并行子代理：

```
> "Create a UserProfile feature: React component, Jest test, and GET /api/users/:id Express route"
```

Claude Code 自动并行执行三个子任务。

### 8.2 工作流框架

#### CCW (Claude-Code-Workflow) — JSON 驱动的多代理框架

```bash
npm install -g claude-code-workflow

# 4 级工作流，从轻量到完全并行分析
/workflow:brainstorm:auto-parallel "Design real-time collaboration system" --count 5
```

#### claude-workflow — YAML 驱动的 54 代理系统

```bash
npm install -g claude-workflow
claude-workflow init
claude-workflow draft "user authentication"
```

---

## 9. Workflow 脚本引擎

这是 Claude Code 内置的多代理编排引擎，通过 `Workflow` 工具调用。

### 9.1 核心概念

Workflow 脚本是 **纯 JavaScript**（非 TypeScript），运行在异步上下文中。核心 API：

| 函数 | 说明 |
|------|------|
| `agent(prompt, opts?)` | 生成一个子代理，支持 `schema` 结构化输出 |
| `pipeline(items, stage1, stage2, ...)` | 流水线并行：每项独立流水线，无阶段间屏障 |
| `parallel(thunks)` | 全屏障并行：所有任务完成后才继续 |
| `phase(title)` | 开启新阶段，后续 agent 分组显示 |
| `log(message)` | 输出进度信息 |

### 9.2 脚本结构模板

```javascript
export const meta = {
  name: 'review-changes',
  description: '多维度代码审查 + 对抗性验证',
  phases: [
    { title: '审查', detail: '按多个维度审查代码变更' },
    { title: '验证', detail: '对抗性验证每个发现' },
  ]
}

// 审查维度
const DIMENSIONS = [
  { key: 'bugs', prompt: 'Find bugs in the diff. Focus on logic errors and edge cases.' },
  { key: 'security', prompt: 'Find security vulnerabilities: injection, XSS, auth, secrets.' },
  { key: 'perf', prompt: 'Find performance issues: N+1 queries, memory leaks, blocking I/O.' },
]

// 流水线：每个维度的发现立即进入验证阶段
const results = await pipeline(
  DIMENSIONS,
  d => agent(d.prompt, {
    label: `review:${d.key}`,
    phase: '审查',
    schema: {
      type: 'object',
      properties: {
        findings: {
          type: 'array',
          items: {
            type: 'object',
            properties: {
              title: { type: 'string' },
              file: { type: 'string' },
              line: { type: 'number' },
              severity: { type: 'string', enum: ['critical', 'warning', 'suggestion'] },
              description: { type: 'string' },
            },
            required: ['title', 'file', 'line', 'severity', 'description']
          }
        }
      },
      required: ['findings']
    }
  }),
  review => parallel(
    review.findings.map(f => () =>
      agent(`Try to refute this finding: "${f.title}" at ${f.file}:${f.line}. Default to refuted=true if uncertain.`, {
        label: `verify:${f.file}:${f.line}`,
        phase: '验证',
        schema: {
          type: 'object',
          properties: {
            isReal: { type: 'boolean' },
            reasoning: { type: 'string' },
          },
          required: ['isReal']
        }
      }).then(v => ({ ...f, verified: v?.isReal ?? false, reason: v?.reasoning }))
    )
  )
)

// 输出确认的发现
const confirmed = results.flat().filter(Boolean).filter(f => f.verified)
log(`Found ${confirmed.length} confirmed issues.`)
return { confirmed }
```

### 9.3 流水线 vs 并行

```
pipeline():  A1→B1→C1   (A1进B1时，A2还在A阶段)
             A2→B2→C2
             A3→B3→C3
             无阶段间屏障，总耗时 = 最慢的单条流水线

parallel():  A1, A2, A3 全部完成
                     ↓ 屏障
             B1, B2, B3 全部完成
             总耗时 = 最慢的A + 最慢的B
```

**默认使用 pipeline()**。只在需要跨所有结果进行去重/合并/全局判断时才使用 parallel()。

### 9.4 高级模式

#### 循环直到收敛（Loop-Until-Dry）
```javascript
const bugs = []
let dry = 0
while (dry < 2) {
  const result = await agent("Find bugs in this codebase.", { schema: BUGS_SCHEMA })
  const fresh = result.bugs.filter(b => !seen.has(key(b)))
  if (!fresh.length) { dry++; continue }
  dry = 0
  fresh.forEach(b => seen.add(key(b)))
  bugs.push(...fresh)
}
```

#### 对抗性验证（多票制）
```javascript
const votes = await parallel(
  Array.from({ length: 3 }, () => () =>
    agent(`Try to refute: ${claim}`, { schema: VERDICT })
  )
)
const survives = votes.filter(Boolean).filter(v => !v.refuted).length >= 2
```

---

## 10. Headless 模式 & SDK 编程化调用

### 10.1 核心命令行参数

```bash
# 基础非交互模式
claude -p "analyze this codebase"

# JSON 结构化输出
claude -p "summarize changes" --output-format json

# 流式 JSON
claude -p "write a function" --output-format stream-json --verbose

# JSON Schema 验证输出
claude -p "extract todos" --json-schema '{"type":"object","properties":{"todos":{"type":"array"}}}'

# 最简启动（跳过配置扫描）
claude --bare -p "quick summary" --allowedTools "Read"

# 限制工具
claude -p "review code" --allowedTools "Read,Grep,Glob"

# 系统提示
claude -p "task" --system-prompt "You are a senior code reviewer."

# 单次无状态
claude -p "task" --no-session-persistence
```

### 10.2 Python SDK

```bash
pip install claude-code-headless
```

```python
from claude_code_headless import call_claude, call_claude_json, call_claude_streaming

# 基础调用
result = call_claude("Summarize README.md", allowed_tools=["Read"])

# JSON 结构化输出
data = call_claude_json("Extract all function names from src/")
print(data["result"])
print(data["usage"])  # Token 用量

# 流式调用
chunks = []
def on_chunk(chunk):
    chunks.append(chunk)
call_claude_streaming("Write a poem about coding", callback=on_chunk)
```

### 10.3 Node.js 编程化多轮编排

```javascript
import { spawn } from "node:child_process";

function runClaude(prompt, allowedTools = [], options = {}) {
  const args = ["--print", "--output-format", "json"];
  for (const tool of allowedTools) {
    args.push("--allowedTools", tool);
  }
  args.push("--prompt", prompt);

  return new Promise((resolve, reject) => {
    const proc = spawn("claude", args, {
      cwd: process.cwd(),
      env: { ...process.env },
      stdio: ["ignore", "pipe", "pipe"],
    });
    
    let stdout = "", stderr = "";
    proc.stdout.on("data", d => stdout += d);
    proc.stderr.on("data", d => stderr += d);
    proc.on("close", code => {
      if (code !== 0) return reject(new Error(stderr));
      try { resolve(JSON.parse(stdout)); }
      catch (e) { reject(e); }
    });
  });
}

async function agentLoop(initialPrompt, allowedTools, { maxIterations = 3 } = {}) {
  let prompt = initialPrompt;
  for (let i = 0; i < maxIterations; i++) {
    const result = await runClaude(prompt, allowedTools);
    // 运行测试 + lint
    // 如果通过 → 返回成功
    // 否则 → 将失败信息反馈到下一轮 prompt
    const testOk = await runTests();
    if (testOk) return { success: true, result, iterations: i + 1 };
    prompt = `Previous attempt failed tests:\n${result.result}\n\nFix the issues and try again.`;
  }
  return { success: false, iterations: maxIterations };
}
```

### 10.4 会话管理

```bash
claude --continue                    # 恢复最近会话
claude --resume <session-id>         # 恢复指定会话
claude --resume <id> --fork-session  # 分支会话
claude --name "auth-refactor"        # 命名会话
```

---

## 11. CI/CD 与自动化集成

### 11.1 GitHub Actions

```yaml
name: Claude Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Claude Code Review
        run: |
          # 安全审核
          claude --bare -p "Review this PR diff for security vulnerabilities. Report each as file:line:severity:description." \
            --allowedTools "Read,Grep,Bash(git:*)" \
            --output-format json > security-report.json
          
          # 代码质量
          claude --bare -p "Review for code quality: naming, complexity, DRY violations." \
            --allowedTools "Read,Grep" \
            --output-format json > quality-report.json
```

### 11.2 管道使用

```bash
# 代码审查
git diff main | claude -p "You are a typo linter. Report each issue as filename:line:issue."

# 自动修复
git diff main | claude -p "Fix all linting errors in the diff."

# JSON 输出给脚本消费
session_id=$(claude -p "Start review" --output-format json | jq -r '.session_id')
```

### 11.3 /loop 定时任务（本地，最长 3 天）

```
/loop 5m /babysit              # 每 5 分钟：自动处理 review、rebase、PR
/loop 30m /slack-feedback      # 每 30 分钟：将 Slack 反馈转为 PR
/loop 1h /pr-pruner            # 每小时：关闭过期 PR
```

### 11.4 /schedule 云端定时任务

```
/schedule a daily job that looks at all PRs shipped since yesterday
and updates our docs based on the changes
```

---

## 12. DeepSeek V4 Pro API 进阶指南

### 12.1 模型概览

| 属性 | DeepSeek V4 Pro |
|------|----------------|
| 架构 | Mixture-of-Experts (MoE) |
| 总参数 | 1.6T（激活 49B） |
| 上下文窗口 | **1M tokens** |
| 混合注意力 | CSA (4× 压缩) + HCA (128× 压缩) |
| 精度 | FP4 + FP8 混合 |
| 推理模式 | Non-think / Think High / Think Max |
| 许可 | MIT 开源 |

### 12.2 Thinking Mode（思考模式）

DeepSeek V4 Pro **默认开启思考模式**。推荐设置：

```python
from openai import OpenAI

client = OpenAI(
    api_key="<your-key>",
    base_url="https://api.deepseek.com",
)

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": "Analyze this codebase..."}],
    thinking={"type": "enabled"},
    reasoning_effort="max",   # 最强推理 (high | max)
    max_tokens=16384,
    stream=True,
)
```

**推理强度选择**：
| Effort | 适用场景 | 推荐上下文 |
|--------|----------|-----------|
| `high` | 日常编码 / 一般推理 | ≥ 64K |
| `max` | 复杂架构 / Agent 任务 / 数学证明 | ≥ 384K |

### 12.3 reasoning_content 回传规则 ⚠️（最重要！）

这是使用 DeepSeek V4 时 **最常见的 400 错误来源**：

> **有工具调用的所有轮次，每条 assistant 消息的 `reasoning_content` 必须在后续请求中原样回传，即使它是空字符串 `""`。**

```python
messages = [{"role": "user", "content": "What's the weather in Beijing and Shanghai?"}]

while True:
    response = client.chat.completions.create(
        model="deepseek-v4-pro",
        messages=messages,
        tools=tools,
        thinking={"type": "enabled"},
    )
    
    # ✅ 最安全的方式：直接 append 完整 message 对象
    msg = response.choices[0].message
    messages.append(msg)  # 自动包含 reasoning_content + content + tool_calls
    
    if not msg.tool_calls:
        break  # 最终答案
    
    for tc in msg.tool_calls:
        result = execute_tool(tc.function.name, json.loads(tc.function.arguments))
        messages.append({"role": "tool", "tool_call_id": tc.id, "content": json.dumps(result)})
```

### 12.4 流式传输中的 reasoning 处理

```python
response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=messages,
    stream=True,
)

reasoning = ""
content = ""

for chunk in response:
    delta = chunk.choices[0].delta
    
    # ✅ 正确：使用属性存在性检查
    if hasattr(delta, 'reasoning_content') and delta.reasoning_content is not None:
        reasoning += delta.reasoning_content
    elif delta.content:
        content += delta.content

# ✅ 拼装时保留 reasoning_content
messages.append({
    "role": "assistant",
    "content": content,
    "reasoning_content": reasoning,  # 必须带上！
})
```

### 12.5 Structured Output / JSON Mode

```python
# JSON 模式
response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[
        {"role": "system", "content": "Respond in JSON format."},
        {"role": "user", "content": "List 3 planets with distances."},
    ],
    response_format={"type": "json_object"},
)

# Strict Function Calling (Beta)
# 使用 beta 端点 + strict: true
client_beta = OpenAI(api_key="<key>", base_url="https://api.deepseek.com/beta")

tools = [{
    "type": "function",
    "function": {
        "name": "extract_user",
        "strict": True,
        "description": "Extract user info from text",
        "parameters": {
            "type": "object",
            "properties": {
                "name": {"type": "string"},
                "age": {"type": "integer", "minimum": 0, "maximum": 150},
                "email": {"type": "string", "format": "email"},
            },
            "required": ["name", "age"],
            "additionalProperties": False,
        },
    },
}]
```

### 12.6 FIM (Fill-In-the-Middle) — Beta

```python
client_beta = OpenAI(api_key="<key>", base_url="https://api.deepseek.com/beta")

response = client_beta.completions.create(
    model="deepseek-v4-pro",
    prompt="def fibonacci(n):\n    # TODO: implement\n",
    suffix="    return result",
    max_tokens=256,
    temperature=0.2,
)
```

### 12.7 DeepSeek V4 Pro 特有参数速查

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `thinking` | `{"type": "enabled"}` / `"disabled"` | `enabled` |
| `reasoning_effort` | `high` / `max` | `high` |
| `frequency_penalty` | ⚠️ 已弃用，无效果 | — |
| `presence_penalty` | ⚠️ 已弃用，无效果 | — |
| `tool_choice` | ⚠️ thinking 模式下不支持 | — |
| `developer` role | ⚠️ 不支持，使用 `system` | — |
| `max_tokens` | ✅ 使用此字段（非 `max_completion_tokens`） | — |

### 12.8 成本优化

| 策略 | 说明 |
|------|------|
| 默认用 flash | `deepseek-v4-flash` ($0.14/M in, $0.28/M out) |
| 需要时才切 pro | `deepseek-v4-pro` ($1.74/M in, $3.48/M out) |
| 仅关键路径用 max | `reasoning_effort="max"` 成本最高 |
| 缓存 reasoning | 持久化存储避免重复推理 |
| 监控 token 消耗 | 追踪 `usage.reasoning_tokens` |

---

## 13. 性能优化与踩坑指南

### 13.1 DeepSeek V4 Pro 接入 Claude Code 的已知限制

| 问题 | 说明 | 解决方案 |
|------|------|----------|
| 无图像支持 | V4 Pro 是纯文本模型 | 视觉任务切换回 Anthropic |
| `[1m]` 后缀 | 直连需要 `[1m]`；代理模式不要加 | 按接入方式配置 |
| 推理质量不稳定 | `CLAUDE_CODE_EFFORT_LEVEL` 未设置 | 设为 `max` |
| 默认超时不够 | 长推理 + 1M 上下文耗时 | 设 `API_TIMEOUT_MS=600000` |
| 鉴权字段名 | 是 `ANTHROPIC_AUTH_TOKEN` 不是 `ANTHROPIC_API_KEY` | 检查拼写 |

### 13.2 reasoning_content 踩坑清单

| 错误现象 | 根因 | 修复 |
|----------|------|------|
| HTTP 400: `reasoning_content must be passed back` | 构建请求时丢弃了 reasoning_content | 保留所有含 tool_calls 的 assistant 消息的 reasoning_content |
| 第二轮对话失败 | 第一轮 tool call 的 reasoning_content 缺失 | 涉及 tool call 的轮次，reasoning_content 永久保留在历史中 |
| 空字符串被丢弃 | `if reasoningContent` truthy 检查 | 改用 `hasattr(delta, 'reasoning_content')` |
| 代理重启后会话失效 | 本地缓存丢失 | 使用持久化缓存（SQLite）或开启新对话 |

### 13.3 高效使用 1M 上下文

V4 Pro 的混合注意力（CSA + HCA）在 1M tokens 时仅需传统方案的 27% FLOPs 和 10% KV 缓存：

- **长代理工作流**：V4 跨工具调用保持推理连贯性，特别适合长时间运行的 Agent
- **DSML 工具调用格式**：XML 格式比 JSON-in-string 更可靠
- **Think Max 模式**：在复杂 agent 任务中达到 SWE Verified 80.6（与 Opus 4.6-Max 持平）

### 13.4 验证 — 最重要的技巧

> **给 Claude 一种验证其输出的方式，它会一直迭代直到正确。**

- **Chrome 扩展**：让 Claude 看到浏览器（前端开发）
- **Desktop App**：内嵌浏览器用于测试 Web 服务器
- **`/simplify`**：并行代理检查代码复用、质量和规范合规
- **并行会话**：3-5 个同时运行的 session，各自在不同 worktree 中

### 13.5 参考资源

- [Claude Code 官方高级用户技巧](https://support.claude.com/zh-CN/articles/14554000)
- [Claude Code 官方文档](https://code.claude.com/docs/en/overview)
- [DeepSeek API 官方文档](https://api-docs.deepseek.com)
- [DeepSeek V4 技术博客 (HuggingFace)](https://huggingface.co/blog/deepseekv4)
- [Claude Code 接入 DeepSeek V4 Pro 完整指南 (阿里云)](https://developer.aliyun.com/article/1736161)
- [Claude Code 搭配 DeepSeek V4-Pro 测评 (阿里云)](https://developer.aliyun.com/article/1734599)
- [SitePoint: Claude Code Autonomous Agent 2026](https://www.sitepoint.com/claude-code-as-an-autonomous-agent-advanced-workflows-2026/)
- [Claude Code Complete Guide 2026](https://www.jitendrazaa.com/blog/ai/claude-code-complete-guide-2026-from-basics-to-advanced-mcp-2/)
- [Claude Code 进阶配置指南 (腾讯云)](https://cloud.tencent.cn/developer/article/2649076)
- [DeepSeek V4 Pro HuggingFace](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)
- [deepseek-roocode-proxy (GitHub)](https://github.com/SpeedyGX/deepseek-roocode-proxy) — reasoning_content 缓存代理
- [CC Switch (GitHub)](https://github.com/farion1231/cc-switch) — 可视化模型切换工具

---

> **最后叮嘱**: DeepSeek V4 Pro + Claude Code 的组合在 2026 年中是性价比最高的编程代理方案之一（成本约为原生 Claude 的 1/7），但需要仔细处理 reasoning_content 回传和超时配置。关注官方更新，特别是 2026 年 7 月 24 日旧模型 (`deepseek-chat`/`deepseek-reasoner`) 下线时间线，确保在此之前完成迁移。
