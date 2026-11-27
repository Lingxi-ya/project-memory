# Project memory file templates

Create these files at the project root by default. Reuse existing equivalent documents in their current locations and record the actual paths in `AGENTS.md`. Keep only applicable sections. Mark unknown items as awaiting a decision, verification, or confirmation as appropriate.

## AGENTS.md

Record known long-term rules when creating the file. If it already exists, preserve its rules and constraints and merge a short project memory section. Adapt this example to the actual file paths and the language of the existing guidance.

```markdown
## Project memory

- Read `PROJECT.md` and `STATUS.md` before starting or resuming project work and when reorienting after context compaction. Consult `TASKS.md` for multiple active tasks and look up relevant decisions and experiments in `LOG.md` and `EXPERIMENTS.md`.
- Use the `project-memory` skill to update project records after a verified milestone, a requirement or decision change, an important experiment result, a change in blockers, or before handing off to another chat. If the skill is unavailable, record what changed, the verification evidence, and the next step.
- Follow the user's latest explicitly confirmed requirements. When resuming, verify the relevant artifacts and working location before taking the next authorized step.
- Record the affected steps and conditions for resuming when a decision or approval is pending. Continue independent work that is already authorized.
```

## PROJECT.md

```markdown
# Project

## Goals and deliverables

## Confirmed scope and constraints

## Acceptance criteria
```

## STATUS.md

Keep the current status brief. Use the project's local time zone. Record the working location when it matters for resuming, including the host, repository, branch, worktree, or baseline revision as needed.

```markdown
# Current status

## Current task and stage

## Last verified milestone

## Blockers and outstanding verification

## Pending decisions or approvals and conditions for resuming

| Pending item | Affected steps | Condition for resuming |
| --- | --- | --- |

## Next step and completion criterion

## Last updated and working location
```

## TASKS.md

Use this file when there is more than one task track. Keep task names or IDs stable so users can select a task by name. Record the designated current task or priorities when they have been established.

```markdown
# Tasks

| Task | Status | Priority | Dependencies | Completion criteria | Next step |
| --- | --- | --- | --- | --- | --- |
```

## LOG.md

Start with `# Project log`. Append significant milestones and decisions in chronological order. An entry can cover the progress and decision from the same milestone. When a decision is superseded, reference the earlier entry and update the current status.

```markdown
## YYYY-MM-DD · Milestone or decision title

- Change or decision
- Rationale and evidence
- Outcome or impact
- Related tasks, user requirements, or artifacts
```

## EXPERIMENTS.md

Create this file when the project has experiments and start it with `# Experiment records`. Give significant experiments stable headings. Record observations and interpretations separately. Include parameters, data versions, seeds, and environment details as needed for reproduction.

```markdown
## YYYY-MM-DD · Experiment title

- Question and related task
- Version, inputs, parameters, and environment
- Reproduction steps
- Observed results and artifact locations
- Conclusions, limitations, and impact on future work
```
