# project-memory · Project continuity for Codex

[简体中文](README.md) | English

`project-memory` is a Codex skill that records project goals, current progress, decision rationale, and important experiment results in project files. When you switch chats, open a new chat in the same project and enter `$project-memory continue`. Codex checks the records against the actual work and picks up from the first actionable step.

## Installation

Enter the following prompt in Codex to install the skill for your user account with the built-in Skill Installer.

```text
$skill-installer Install project-memory from https://github.com/Lingxi-ya/project-memory/tree/main/project-memory
```

For manual installation, clone this repository and copy the entire [project-memory/](project-memory/) directory to one of the locations below.

| Scope | `SKILL.md` location after copying |
| --- | --- |
| All projects for the current user | `~/.agents/skills/project-memory/SKILL.md` |
| A single Git project | `<project-root>/.agents/skills/project-memory/SKILL.md` |

`~` is your home directory. Keep the `agents/` and `references/` folders when copying. After installation, type `$project-memory` in Codex to confirm that the skill is available. If it does not appear, restart Codex and try again. [Official Codex skills guide](https://learn.chatgpt.com/docs/build-skills)

## Usage

Open **the project you want to manage** in Codex. Copy the prompt for the operation you want to run.

| Operation | Prompt | What Codex does |
| --- | --- | --- |
| Initialize | `$project-memory initialize` | Creates any missing project goals, status, and log files, writes the first checkpoint, and adds project memory guidance to `AGENTS.md`. It preserves existing rules and reuses equivalent documents. |
| Save | `$project-memory save` | Checks existing work and verification results, then records what changed, what needs a decision or approval, and what to do next. Use it after a milestone, a requirement change, an important experiment result, or before switching chats. |
| Check | `$project-memory check` | Performs a read-only check of the records, working location, artifacts, and verification evidence. Reports the next actionable step, results that need rechecking, and what would clear any blockers. |
| Continue | `$project-memory continue` | Checks the active task, artifacts, and verification evidence, then takes the first authorized step whose prerequisites are met. Steps that require approval stay pending. |

If there are several tasks, you can add the task name after `check` or `continue`, for example `$project-memory continue Sample review`. If you omit the name, Codex uses the designated current task or the only task ready to resume. If several tasks are plausible, it asks you to choose.

For example, suppose you raise the acceptance threshold from 64 to 96 and require approval before publishing. Enter `$project-memory save` to record the change. Then open a new chat in the same project and enter `$project-memory continue`. Codex checks the existing samples against 96 and leaves publishing pending your approval.

Existing project records can stay in their current language. You can use task names in that language with the English commands.

## Project memory files

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Long-term project rules and guidance for reading and updating project memory |
| `PROJECT.md` | Goals, scope, deliverables, and acceptance criteria |
| `STATUS.md` | Current task, verification progress, pending decisions, conditions for resuming, and the next step |
| `LOG.md` | Milestones, major decisions, and the reasons behind them |
| `TASKS.md` | Priorities, dependencies, and completion criteria for multiple tasks, created as needed |
| `EXPERIMENTS.md` | Experiment parameters, reproduction steps, results, and conclusions, created as needed |

Codex usually reads `PROJECT.md` and `STATUS.md` first, then looks up other records as needed. See the [skill instructions](project-memory/SKILL.md) and [project file templates](project-memory/references/project-files.md) for details.
