# project-memory · Codex 项目记忆与接续

简体中文 | [English](README.en.md)

`project-memory` 是一个 Codex Skill。它把项目目标、当前进度、决策理由和重要实验结果写入项目文件。换聊天时，在同一个项目里输入 `$project-memory continue`，Codex 会核对记录和实际产物，从第一个可以执行的步骤接着做。

## 安装

在 Codex 中输入下面这句话，让内置的 Skill Installer 安装到用户技能目录。

```text
$skill-installer 从 https://github.com/Lingxi-ya/project-memory/tree/main/project-memory 安装 project-memory
```

也可以手动安装。克隆本仓库后，把仓库内的 [project-memory/](project-memory/) 目录完整复制到下列位置之一。

| 使用范围 | 安装后 `SKILL.md` 的位置 |
| --- | --- |
| 当前用户的所有项目 | `~/.agents/skills/project-memory/SKILL.md` |
| 单个 Git 项目 | `<项目根目录>/.agents/skills/project-memory/SKILL.md` |

`~` 表示当前用户的主目录。复制时保留目录里的 `agents/` 和 `references/`。安装后，在 Codex 输入 `$project-memory` 确认可以选中该 Skill。若没有出现，重启 Codex 后再试。[Codex 官方 Skill 文档](https://learn.chatgpt.com/docs/build-skills)

## 使用

在 Codex 中打开**要管理的项目**，然后输入对应命令。

| 操作 | 输入 | 会发生什么 |
| --- | --- | --- |
| 初始化 | `$project-memory initialize` | 创建缺少的项目目标、状态和日志文件，写入首个检查点，并在 `AGENTS.md` 添加读写约定。已有规则和等效文档会保留。 |
| 保存 | `$project-memory save` | 核对当前产物与验证结果，记录发生的变化、待确认事项和下一步。适合在验收完成、需求改变、实验有重要结果或准备换聊天时使用。 |
| 检查 | `$project-memory check` | 只读核对项目记录、工作位置、产物及验证证据，指出可执行的下一步、需要复核的结果和阻塞的解除条件。 |
| 继续 | `$project-memory continue` | 核对当前任务、产物和验证证据，执行第一个前置条件满足且已获授权的步骤。需要批准的步骤保持待办。 |

如果项目有多条任务线，可以在 `check` 或 `continue` 后加任务名，例如 `$project-memory continue 样本复核`。省略任务名时，Codex 会采用已明确的当前任务或唯一可接续的任务。有多个合理候选时，它会请你选择。

例如，你把验收阈值从 64 改为 96，并要求发布前先确认。输入 `$project-memory save` 记录变更。随后在同一个项目的新聊天输入 `$project-memory continue`，Codex 会按 96 复核已有样本，把发布留到你批准之后。

已有的中文项目记录可以直接继续使用。英文命令也可以搭配中文任务名。

## 项目记忆文件

| 文件 | 用途 |
| --- | --- |
| `AGENTS.md` | 长期项目规则和项目记忆的读写约定 |
| `PROJECT.md` | 目标、范围、交付物和验收标准 |
| `STATUS.md` | 当前任务、验证进度、待确认事项、恢复条件和下一步 |
| `LOG.md` | 里程碑、重要决策及其依据 |
| `TASKS.md` | 多条任务线的优先级、依赖和完成条件，按需创建 |
| `EXPERIMENTS.md` | 实验参数、复现方法、结果和结论，按需创建 |

Codex 通常先读 `PROJECT.md` 和 `STATUS.md`，再按需查看其他文件。详细规则见 [Skill 说明](project-memory/SKILL.md) 和 [项目文件模板](project-memory/references/project-files.md)。
