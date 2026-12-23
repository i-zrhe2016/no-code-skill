# no-code-skill

在“不写代码模式”和“正常模式”之间切换的 Claude Code skill（skill 名：`code-mode-switch`）。

用途：流程还没确认时不让 Claude 改代码，同时工具调用和自动化照常进行。

## 解决什么问题

只想“不写代码”时，Plan mode 限制得太多：它偏向只读，会改变状态的工具调用会被拦住或需要逐条批准，自动化跑不顺。

本 skill 只限制写代码和实现功能，读取、测试、构建、MCP 自动化照常执行。**使用时保持正常的权限模式，不要切到 Plan mode。**

## 安装

### 个人级（所有项目可用）

macOS / Linux：

```bash
git clone https://github.com/i-zrhe2016/no-code-skill.git ~/.claude/skills/code-mode-switch
```

Windows PowerShell：

```powershell
git clone https://github.com/i-zrhe2016/no-code-skill.git "$HOME\.claude\skills\code-mode-switch"
```

### 项目级（只在当前项目可用）

在项目根目录执行：

```bash
mkdir -p .claude/skills/code-mode-switch
curl -fsSL https://raw.githubusercontent.com/i-zrhe2016/no-code-skill/main/SKILL.md \
  -o .claude/skills/code-mode-switch/SKILL.md
```

仓库为私有时，`curl` 无法直接下载，请克隆后手动复制 `SKILL.md`。

### 验证

启动 Claude Code，输入 `/code-mode-switch`，应回复已进入不写代码模式。如果找不到该命令，重启 Claude Code 再试。

## 使用

| 操作 | 命令 | 或直接说 |
|---|---|---|
| 进入不写代码模式 | `/code-mode-switch` | 进入不写代码模式 |
| 回到正常模式 | `/code-mode-switch 正常` | 进入正常模式 |

推荐流程：

1. 进入不写代码模式。
2. 描述需求，让 Claude 读代码、跑现有脚本，并给出执行流程。
3. 讨论、修改，直到流程确定。
4. 进入正常模式，按确认的流程实现。

“好的”“可以”“继续”只表示认可方案，不会切换模式。

## 两种模式的区别

| 操作 | 不写代码模式 | 正常模式 |
|---|---|---|
| 读文件、搜索、查日志和状态 | 允许 | 允许 |
| 运行现有脚本、测试、构建，MCP 自动化 | 允许 | 允许 |
| 新建或修改代码、配置文件 | 禁止 | 允许 |
| 写临时脚本实现功能，或用命令绕过去改文件 | 禁止 | 允许 |
| 回复中贴实现代码或 diff | 禁止 | 允许 |
| 提交、推送、部署、删除 | 明确要求时才执行 | 按常规权限 |

## 更新

个人级安装：

```bash
git -C ~/.claude/skills/code-mode-switch pull
```

项目级安装：重新执行上面的 `curl` 命令。

## 卸载

删除对应的 `code-mode-switch` 目录即可。

## 限制

skill 是对模型的指令约束，不是硬性拦截。如需保证某些操作绝对无法执行，请在工具权限层面配置拒绝规则。
