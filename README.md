# no-code-skill

在“不写代码模式”和“正常模式”之间切换的 Claude Code skill（skill 名：`code-mode-switch`）。

用途：流程和方案还没确认时，防止 Claude 直接改代码。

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
2. 描述需求，让 Claude 读代码并给出执行流程。
3. 讨论、修改，直到流程确定。
4. 进入正常模式，按确认的流程实现。

## 两种模式的区别

| | 不写代码模式 | 正常模式 |
|---|---|---|
| 读文件、搜索、查状态和日志 | 允许 | 允许 |
| 新建、修改、删除文件 | 禁止 | 允许 |
| 提交、推送、部署等改变状态的操作 | 禁止 | 按常规权限 |
| 回复中贴实现代码或 diff | 禁止 | 允许 |

“好的”“可以”“继续”只表示认可方案，不会切换模式。

## 更新

个人级安装：

```bash
git -C ~/.claude/skills/code-mode-switch pull
```

项目级安装：重新执行上面的 `curl` 命令。

## 卸载

删除对应的 `code-mode-switch` 目录即可。

## 限制

skill 是对模型的指令约束，不是硬性拦截。如需保证绝对无法写入，请在工具权限层面禁用写操作。
