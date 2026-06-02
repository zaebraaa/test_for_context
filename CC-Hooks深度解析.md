# Claude Code Hooks 深度解析：原理、机制与直观解释

> 把 Hooks 理解为 **AI 编程助手的 git hooks** — 它们不是建议，而是硬性执行。

---

## 目录

1. [整体架构：一个 UNIX 进程协议](#1-整体架构一个-unix-进程协议)
2. [PreToolUse — 门禁系统](#2-pretooluse--门禁系统)
3. [PostToolUse — 事后自动处理器](#3-posttooluse--事后自动处理器)
4. [PostToolUseFailure — 故障告警器](#4-posttoolusefailure--故障告警器)
5. [UserPromptSubmit — 输入预处理网关](#5-userpromptsubmit--输入预处理网关)
6. [SessionStart — 开机自启动脚本](#6-sessionstart--开机自启动脚本)
7. [Stop / SubagentStop — "再检查一下"模式](#7-stop--subagentstop--再检查一下模式)
8. [PreCompact — 记忆保存器](#8-precompact--记忆保存器)
9. [完整生命周期流程图](#9-完整生命周期流程图)

---

## 1. 整体架构：一个 UNIX 进程协议

### 1.1 核心思想

Claude Code 的 Hooks 系统本质上是一个 **确定性的进程间通信协议**：

```
Claude Code 主进程
       │
       │  生命周期事件触发
       ↓
  ┌─────────────────┐
  │ 事件分发器       │  ← 从 settings.json 读取配置
  │ (Event Dispatcher)│
  └────────┬────────┘
           │
           ├── Matcher 过滤：这个事件归这个 hook 管吗？
           │       │
           │       └── 不匹配 → 跳过，零开销
           │
           ├── If 条件检查（可选）：进一步缩小范围
           │       │
           │       └── 不匹配 → 跳过，进程都不启动
           │
           ↓
  ┌─────────────────┐
  │ fork() 子进程    │  ← 启动你的 hook 脚本
  │                 │
  │ stdin  ← JSON   │  ← 事件上下文（谁、什么、在哪）
  │ stdout → JSON   │  ← 决策/上下文（可选的）
  │ stderr → 文本   │  ← 反馈给 Claude 看
  │ exit code       │  ← 0=放行, 2=阻止, 其他=警告
  └─────────────────┘
```

**关键洞察**：整个协议只有三个通道 — **stdin (输入)、stdout (输出的JSON)、exit code (决策)**。你的 hook 脚本可以用任何语言写，只要它会读 stdin、写 stdout、返回 exit code。

### 1.2 退出码语义（为什么要用 2 表示阻止？）

| 退出码 | 含义 | Claude Code 的反应 | 类比 |
|--------|------|-------------------|------|
| **0** | "一切正常，继续" | 放行，可选读取 stdout 的 JSON | 绿灯 |
| **2** | "停！有问题" | **硬阻止**，stderr 喂给 Claude 纠错 | 红灯 + 罚单说明 |
| **1/其他** | "我崩了但不关你事" | 记一条警告，继续执行 | 黄灯闪烁 |

为什么是 2 而不是 1？因为 Unix 惯例中 exit 1 = 通用错误。如果 hook 脚本因为 bug 崩了（exit 1），Claude Code 不应该因此卡住整个工作流。所以 **exit 2 被专门保留为"有意阻止"的语义**，exit 0 是放行，exit 1 是"我挂了但你继续"。

### 1.3 stdin JSON 的通用结构

所有 hook 事件都会收到这些公共字段：

```json
{
  "session_id": "abc123...",
  "transcript_path": "/tmp/claude-transcript-xxx.jsonl",
  "cwd": "/home/user/project",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse"
}
```

---

## 2. PreToolUse — 门禁系统

### 2.1 直观类比：机场安检

想象你要过机场安检：

- **你（Claude）** 想带一件物品（执行一个工具调用）通过安检门
- **PreToolUse** 就是那道安检门 + 安检员
- 安检员检查你的物品 → 没问题（exit 0） → 放行
- 安检员发现违禁品 → 拦住（exit 2） → 告诉你为什么不能带（stderr）
- 安检员把危险物品换成安全的（`updatedInput`） → 给你一个替代品 → 放行
- 安检机器坏了（exit 1） → 不管了，让你过去

### 2.2 触发时机

**在工具实际执行之前**。Claude 已经决定要调用 `Bash("rm -rf /build")`，但命令**还没跑**。

### 2.3 它能做什么

| 能力 | 实现方式 | 说明 |
|------|----------|------|
| **阻止执行** | exit 2 | 工具调用被取消，stderr 喂给 Claude |
| **修改输入** | stdout JSON 的 `updatedInput` | 在工具执行前替换参数 |
| **放行** | exit 0（默认） | 工具正常执行 |
| **注入上下文** | stdout JSON 的 `additionalContext` | 在工具执行前给 Claude 附加上下文 |
| **改变权限决策** | `permissionDecision: "deny/allow/ask"` | 覆盖默认的权限判断 |

### 2.4 它能拦截什么

收到的事件 JSON（以 Bash 为例）：

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_use_id": "toolu_01ABC123",
  "tool_input": {
    "command": "rm -rf /tmp/build",
    "description": "Clean build directory"
  }
}
```

不同工具的 `tool_input` 字段：

| 工具 | tool_input 字段 |
|------|----------------|
| **Bash** | `command`, `description`, `timeout` |
| **Write** | `file_path`, `content` |
| **Edit** | `file_path`, `old_string`, `new_string` |
| **Read** | `file_path`, `offset`, `limit` |
| **Glob** | `pattern`, `path` |
| **Grep** | `pattern`, `path`, `glob` |
| **WebFetch** | `url`, `prompt` |

### 2.5 退出码行为细节

```
Exit 0 + 无 stdout    → 放行（最常见）
Exit 0 + stdout JSON  → 放行，并应用 JSON 中的决策
Exit 2                → 阻止，stderr 第一行作为阻止原因喂给 Claude
Exit 1                → 警告（"Hook failed"），但放行
```

### 2.6 多 Hook 决策冲突时的优先级

当多个 PreToolUse hook 返回不同决策时：

```
deny > defer > ask > allow
```

**阻止优先** — 只要有一个 hook 说 deny，就 deny。

### 2.7 实战：输出 JSON 精确控制

```bash
#!/bin/bash
# .claude/hooks/bash-guard.sh

INPUT=$(cat)  # 从 stdin 读取整个 JSON
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')

# 检查危险模式
if echo "$COMMAND" | grep -qE 'rm -rf|sudo|> /dev/'; then
  # 阻止：输出结构化决策
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Blocked dangerous command"
    }
  }'
  exit 0  # 注意：输出 JSON 决策用 exit 0，不是 exit 2！
else
  exit 0  # 放行
fi
```

> ⚠️ **重要区分**：`exit 2` = 原始阻止（stderr 作为文本反馈）；`exit 0 + JSON permissionDecision: deny` = 结构化阻止（`permissionDecisionReason` 作为反馈）。两者都能阻止，但结构化方式提供更好的反馈信息。

---

## 3. PostToolUse — 事后自动处理器

### 3.1 直观类比：自动扫地机器人

想象一个餐厅厨房：

- **厨师（Claude）** 做了一道菜（执行了一个工具调用）
- **PostToolUse** 就是那个在厨师做完菜后立刻过来擦桌子的自动机器人
- 它不阻止厨师做菜（菜已经做好了），但它可以：
  - 自动擦干净桌面（`npx prettier --write`）
  - 记录今天做了什么菜（日志）
  - 提醒厨师"盐放多了"（注入反馈上下文）

### 3.2 核心特点：**不能阻止**

这是 PreToolUse 和 PostToolUse 之间**最关键的差异**：

```
PreToolUse:  可以阻止 → 工具还没执行，来得及拦截
PostToolUse: 不能阻止 → 工具已经执行了，木已成舟
```

PostToolUse 的 exit 2 **不会**撤销已经完成的操作。它只会把 stderr 作为反馈信息注入到 Claude 的对话中。

### 3.3 它能做什么

| 能力 | 示例 |
|------|------|
| **自动格式化** | Write/Edit 后自动 `npx prettier --write` |
| **自动 Lint** | 写代码后自动 `npx eslint --fix` |
| **日志记录** | 记录所有 Bash 命令到 SQLite |
| **触发后续操作** | 写完测试文件后自动运行测试 |
| **注入反馈** | Lint 失败后把错误信息注入 Claude 上下文 |

### 3.4 收到的事件 JSON

PostToolUse 收到的 JSON 比 PreToolUse 多了一个关键字段 —— **工具的返回结果**：

```json
{
  "hook_event_name": "PostToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test"
  },
  "tool_response": {
    "exitCode": 1,
    "stdout": "3 tests failed...",
    "stderr": ""
  }
}
```

### 3.5 典型配置：写后自动格式化

```json
{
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
  ]
}
```

每次 Claude 编辑或写入文件后，Prettier 自动运行。

### 3.6 上下文注入（进阶）

PostToolUse 可以通过 stdout JSON 向 Claude 注入附加上下文：

```json
{
  "hookEventName": "PostToolUse",
  "additionalContext": "After formatting: 2 style violations were auto-fixed. The file now passes all lint rules."
}
```

这段文字会被注入到 Claude 的对话中，让 Claude "知道"格式化发生了什么。

---

## 4. PostToolUseFailure — 故障告警器

### 4.1 直观类比：烟雾报警器

- **PostToolUse** = 做完饭后擦桌子
- **PostToolUseFailure** = 做完饭后发现厨房着火了（工具执行失败）

### 4.2 触发条件

只在工具调用**失败**时触发（如 Bash 命令返回非零退出码、文件读取失败等）。

### 4.3 典型用途

```json
{
  "PostToolUseFailure": [
    {
      "matcher": "Bash",
      "hooks": [
        {
          "type": "command",
          "command": "python3 .claude/hooks/alert-on-failure.py"
        }
      ]
    }
  ]
}
```

当构建或测试失败时，发送桌面通知或 Slack 消息。

### 4.4 重要限制

- **不能阻止**（和 PostToolUse 一样，事情已经发生了）
- 只能记录、告警、注入反馈

---

## 5. UserPromptSubmit — 输入预处理网关

### 5.1 直观类比：邮件过滤器

想象你的公司邮箱有一个 **邮件安检系统**：

- 你写的每一封邮件（用户输入的 prompt），在发出去之前，都会先经过这个安检系统
- 安检系统可以：
  - 检查有没有敏感信息（身份证号、密码） → 拦截
  - 自动附加签名档（注入项目上下文）
  - 把邮件分类标记（识别关键词触发 skill）
  - 翻译/改写（预处理输入）

### 5.2 触发时机

**用户按下回车后，Claude 看到 prompt 之前**。这是所有 hook 事件中**最早接触用户输入**的点。

### 5.3 数据流

```
用户输入 → UserPromptSubmit hook → Claude 处理
                ↑
           可以在这里:
           - 阻止（exit 2）
           - 增强（stdout 注入上下文）
           - 日志
```

### 5.4 它能做什么

| 能力 | 说明 |
|------|------|
| **阻止敏感输入** | 检测到密码/密钥 → exit 2 阻止 |
| **注入上下文** | 自动附加当前 git 分支、项目状态 |
| **关键词触发** | 检测到特定词汇，自动激活相应 skill |
| **输入日志** | 记录所有用户输入用于审计 |

### 5.5 实战：自动注入项目状态

```json
{
  "UserPromptSubmit": [
    {
      "hooks": [
        {
          "type": "command",
          "command": "sh -c 'echo \"Current branch: $(git branch --show-current 2>/dev/null || echo N/A)\"'"
        }
      ]
    }
  ]
}
```

每次用户发消息，Claude 都会先看到 "Current branch: feat/login" 这样的上下文。

### 5.6 超时注意

UserPromptSubmit 的 `command`/`http`/`mcp_tool` 类型 hook 的默认超时降低为 **30 秒**（普通 hook 是 600 秒），因为你不应该在用户每次发消息时阻塞太久。

---

## 6. SessionStart — 开机自启动脚本

### 6.1 直观类比：操作系统开机自启动程序

当你打开电脑时：
- Dropbox 自动启动同步
- 杀毒软件自动加载
- 终端自动打开并 cd 到工作目录

**SessionStart** 就是 Claude Code 的"开机自启动"。

### 6.2 四种触发源

`source` 字段告诉你**为什么**触发了 SessionStart：

| source | 含义 | 何时发生 |
|--------|------|----------|
| `startup` | 全新启动 | `claude` 命令启动新会话 |
| `resume` | 恢复会话 | `claude --continue` 或 `--resume` |
| `clear` | 清空对话 | 用户执行 `/clear` |
| `compact` | 上下文压缩后 | 自动或手动压缩后重新开始 |

### 6.3 它能做什么（不能阻止）

SessionStart 的 exit code 不会阻止会话启动（会话已经开始了），但 **stdout 会被注入为 Claude 的初始上下文**。

```json
{
  "SessionStart": [
    {
      "matcher": "startup|resume",
      "hooks": [
        {
          "type": "command",
          "command": "sh -c 'echo \"## Project State\n- Branch: $(git branch --show-current)\n- Status: $(git status --short | wc -l) files changed\n- Last commit: $(git log -1 --oneline)\n\"'"
        }
      ]
    }
  ]
}
```

### 6.4 环境变量持久化

SessionStart hook 可以通过写入 `$CLAUDE_ENV_FILE` 来设置在整个会话中持续存在的环境变量。这对于动态配置非常有用。

---

## 7. Stop / SubagentStop — "再检查一下"模式

### 7.1 直观类比：质量控制员

想象一个工厂流水线：

- 工人（Claude）觉得产品做完了，准备装箱出厂
- **Stop hook** = 质检员在装箱前做最后一轮检查
- 如果质检员发现缺陷 → "等一下，这里没做好，回去重做"（exit 2）
- 如果一切 OK → "通过，可以出厂"（exit 0）

### 7.2 触发时机

**Claude 认为自己完成了当前响应，准备停下来等待用户下一条消息时。**

### 7.3 Stop 的特殊之处：exit 2 不是"阻止"而是"继续工作"

这是最容易搞混的地方：

| Hook 事件 | exit 2 的含义 |
|-----------|--------------|
| PreToolUse | **阻止工具执行** |
| Stop | **继续工作** — stderr 成为新的 prompt，Claude 继续响应 |

当 Stop hook 返回 exit 2 时，Claude 不会停下来，而是：
1. 读取 stderr 内容
2. 将 stderr 作为新的指令/反馈
3. 继续生成响应（回到 agentic loop 的思考阶段）

### 7.4 实战：强制完成检查清单

```json
{
  "Stop": [
    {
      "hooks": [
        {
          "type": "command",
          "command": "python3 .claude/hooks/completion-checklist.py"
        }
      ]
    }
  ]
}
```

```python
# .claude/hooks/completion-checklist.py
import json, sys

data = json.load(sys.stdin)

# 检查：新文件是否添加了测试？
# 检查：是否所有 TODO 都已处理？
issues = check_completion(data)

if issues:
    print(f"COMPLETION CHECK FAILED:\n" + "\n".join(issues), file=sys.stderr)
    sys.exit(2)  # 让 Claude 继续工作
else:
    sys.exit(0)  # 放行，允许停止
```

### 7.5 SubagentStop — 子代理版本

与 Stop 相同但针对子代理。`agent_type` 字段告诉你是什么类型的子代理完成了。

---

## 8. PreCompact — 记忆保存器

### 8.1 直观类比：搬家前打包贵重物品

想象你要搬家（上下文压缩）：

- 搬家工人会把你家所有东西打包进箱子（`/compact` 会浓缩上下文）
- 但有些东西不能随便打包 — 比如重要文件、正在进行的项目的状态
- **PreCompact** 就是搬家前你亲自把贵重物品装进随身包的那个动作

### 8.2 什么是上下文压缩？

Claude Code 的对话会越来越长。当上下文窗口快满时，系统会自动把历史对话"摘要化"（compact）：

```
压缩前：30 条详细对话历史
      ↓ /compact
压缩后：1 条摘要 + 最后 5 条对话
```

这意味着**压缩前的细节会被丢弃**。

### 8.3 PreCompact 的作用

在压缩**之前**，给你一个机会保存关键信息：

```json
{
  "PreCompact": [
    {
      "matcher": "auto",
      "hooks": [
        {
          "type": "command",
          "command": "python3 .claude/hooks/save-state.py"
        }
      ]
    }
  ]
}
```

```python
# .claude/hooks/save-state.py
import json, sys

data = json.load(sys.stdin)

# 从 transcript 中提取关键信息
# - 当前在做什么任务？
# - 做了哪些修改？
# - 有哪些 TODO 还没做？
state = extract_critical_state(data['transcript_path'])

# 输出给 Claude 作为压缩指令的一部分
print(json.dumps({
    "hookEventName": "PreCompact",
    "customInstructions": f"CRITICAL: Preserve this context after compaction:\n{state}"
}))
```

### 8.4 两种触发方式

| trigger | 含义 |
|---------|------|
| `manual` | 用户手动执行 `/summarize` |
| `auto` | 系统自动触发（上下文快满了） |

### 8.5 为什么要关心 PreCompact？

长对话中，这是**唯一能让你在 Claude "失忆"前抢救信息的机会**。没有 PreCompact，压缩后 Claude 可能：
- 忘记当前在做什么任务
- 忘记之前做的设计决策
- 重复已经做过的工作

---

## 9. 完整生命周期流程图

```
                     ┌─────────────┐
                     │ 启动/恢复    │
                     └──────┬──────┘
                            │
                     ╔══════╧═══════╗
                     ║ SessionStart ║  ← 加载上下文、设置环境
                     ╚══════╤═══════╝
                            │
              ┌─────────────┴─────────────┐
              │   等待用户输入              │
              └─────────────┬─────────────┘
                            │
                     ╔══════╧══════════════╗
                     ║ UserPromptSubmit    ║  ← 预处理：过滤/增强/阻止
                     ╚══════╤═════════════╝
                            │
              ┌─────────────┴─────────────┐
              │   Claude 思考 & 规划       │
              └─────────────┬─────────────┘
                            │
              ┌─────────────┴─────────────┐
              │   决定调用工具              │
              └─────────────┬─────────────┘
                            │
                     ╔══════╧═══════╗
                ┌─── ║ PreToolUse  ║  ← ✅ 可以阻止、修改输入
                │    ╚══════╤═══════╝
                │    ┌──────┴──────┐
                │    │ 工具实际执行  │
                │    └──────┬──────┘
                │           │
                │    ┌──────┴──────┐
                │    │  成功？失败？ │
                │    └──┬───────┬──┘
                │       │       │
                │  ╔════╧══╗ ╔══╧══════════════╗
                │  ║PostTool║ ║PostToolUseFailure║  ← ❌ 不能阻止，只能记录/告警
                │  ║  Use   ║ ╚══════════════════╝
                │  ╚════╤═══╝
                │       │
                │  ┌────┴────┐
                │  │ 回到思考  │ ← 循环
                │  └────┬────┘
                │       │
              ┌─┴───────┴──────┐
              │ Claude 准备停止 │
              └───────┬────────┘
                      │
               ╔══════╧══════╗
          ┌─── ║    Stop     ║  ← exit 2 = "继续工作，别停"
          │    ╚══════╤══════╝
          │           │
          │    ┌──────┴──────┐
          │    │ exit 0？    │
          │    │ 放行，停止   │
          │    └──────┬──────┘
          │           │
          │    ┌──────┴──────┐
          │    │ 等待下一条   │ ← 循环
          │    │ 用户输入     │
          │    └──────┬──────┘
          │           │
          └───────────┘

上下文快满时，随时可能触发：

               ╔════════════╗
               ║ PreCompact ║  ← 在失忆前抢救关键信息
               ╚════════════╝

会话结束时：

               ╔════════════╗
               ║ SessionEnd ║  ← 清理、保存分析数据
               ╚════════════╝
```

---

## 附录：能力矩阵速查表

| Hook 事件 | 可阻止？ | 可修改输入？ | 可注入上下文？ | 默认超时 | Matcher 字段 |
|-----------|:---:|:---:|:---:|------|------|
| **PreToolUse** | ✅ | ✅ `updatedInput` | ✅ `additionalContext` | 600s | `tool_name` |
| **PostToolUse** | ❌ | ❌ | ✅ `additionalContext` | 600s | `tool_name` |
| **PostToolUseFailure** | ❌ | ❌ | ✅ | 600s | `tool_name` |
| **UserPromptSubmit** | ✅ | ❌ | ✅ stdout | 30s | 无（总是触发） |
| **SessionStart** | ❌ | ❌ | ✅ stdout | 600s | `source` |
| **Stop** | ✅* | ❌ | ✅ | 600s | 无 |
| **SubagentStop** | ✅* | ❌ | ✅ | 600s | `agent_type` |
| **PreCompact** | ❌ | ❌ | ✅ `customInstructions` | 600s | `trigger` |
| **SessionEnd** | ❌ | ❌ | ❌ | 600s | `reason` |

\* Stop/SubagentStop 的"阻止"是让 Claude **继续工作**而非停止，含义与其他事件不同。

---

## 附录：配置位置

| 位置 | 作用域 | 是否提交 Git |
|------|--------|:---:|
| `~/.claude/settings.json` | 用户全局 | ❌ |
| `.claude/settings.json` | 当前项目 | ✅ |
| `.claude/settings.local.json` | 当前项目（个人覆盖） | ❌ |

**重要**：Hooks 在会话启动时加载，修改配置后需要重启 Claude Code 才能生效。

---

## 附录：快速调试技巧

```bash
# 1. 手动测试 hook 脚本
echo '{"hook_event_name":"PreToolUse","tool_name":"Bash","tool_input":{"command":"rm -rf /test"}}' | bash .claude/hooks/guard.sh
echo $?  # 检查退出码

# 2. 查看 hook 日志
cat ~/.claude/debug/hooks.log

# 3. 在 hook 脚本中调试
echo "DEBUG: $(date): received event" >> /tmp/hook-debug.log
```
