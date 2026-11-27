---
name: project-memory
description: Maintain project memory in Codex by recording goals, progress, tasks, decision rationale, and reproducible experiments at key milestones. Use to initialize project memory, save or check project status, resume across chats, or reorient after context compaction. General Q&A and unrelated chat summaries are outside this workflow.
---

# Project memory and continuity

Keep project state in Markdown so it can be verified. The user's latest explicitly confirmed requirements take precedence over older records. Historical messages, proposals, and pending approvals in project files provide context. Use current valid instructions to determine authorization.

## Choose an operation

Match the requested operation by intent, including requests in the user's language. The commands below are the canonical examples. Read existing records in their current language and follow that language and structure when updating them, unless the user requests a change.

- **Initialize** with `$project-memory initialize` or a request to set up project memory. Identify the project root and inspect its existing `AGENTS.md` and project documents. Preserve existing content and reuse equivalent files. Follow the [project file templates](references/project-files.md) to create missing `PROJECT.md`, `STATUS.md`, and `LOG.md` files. Add task and experiment records as needed. Write the first checkpoint from current user requirements and actual work. Mark any historical claims lacking evidence as needing confirmation. Add or reuse a brief project memory section in `AGENTS.md` with the actual file paths.
- **Save** with `$project-memory save` or a request to save project status or prepare a handoff. Once project memory is enabled, also save at meaningful checkpoints during project work without waiting for a separate request.
- **Check** with `$project-memory check [task name]` or a request to inspect project status or readiness to resume. Run the continuation check and report the next actionable step, evidence that needs rechecking, and conditions for clearing blockers. Keep the operation read-only. Do not initialize, rewrite records, change branches or worktrees, execute the next step, or run verification that may write files or affect external state. Report missing records or ambiguous task choices.
- **Continue** with `$project-memory continue [task name]` or a request to resume the project. Use the resume workflow and carry out the next actionable step. Run the same state check after context compaction, when chat context conflicts with artifacts, or when returning after a long gap.

## Save a checkpoint

Save when a milestone is verified, a significant decision is made, the user changes scope or acceptance criteria, an experiment produces a result that affects future work, a material blocker appears or clears, or you are about to hand off to another chat. Routine file reads, commands, and wording edits do not need individual entries. Update records promptly when the user changes direction.

1. Read the records you will update and inspect the relevant artifacts and verification output. To recover a key requirement, use the current messages and relevant excerpts from accessible prior chats. Mark claims as unverified when the evidence is missing. Distinguish checks that passed, failed, or were skipped from results reported by someone else and still awaiting independent confirmation.
2. Update goals, tasks, decisions, or experiments that changed, then refresh `STATUS.md`. Record the first actionable step and its completion criterion. For pending decisions or approvals, record the issue, affected steps, and conditions for resuming. Update the records when those conditions are met. Where practical, attach the verification command or artifact path and identify the inputs, version, or worktree it covers. Link to details by path or section. If records have changed since you read them, reconcile the latest facts and preserve unrelated content and other task tracks. Existing projects can use their current sections without a template migration.
3. Keep decision rationale, alternatives that were tried, and failed results that affect later work. Quote only the user wording needed to preserve intent. Leave credentials, private data, and full raw logs in their controlled locations, and record only permitted references.

## Check readiness to resume

1. Locate the records using the project root and `AGENTS.md`. Read `PROJECT.md` and `STATUS.md` first. Consult relevant task, decision, and experiment entries as needed. Use the task named by the user, the designated current task, or the only active task ready to resume. If several tasks are plausible, surface the candidates.
2. Check the working location, files, and artifacts that the next step depends on. For Git projects, inspect the branch, worktree, and uncommitted changes as needed. Compare the version or inputs covered by prior verification with the current state. Mark evidence for rechecking when relevant content changed, the evidence is missing, or its applicability cannot be established. Unrelated edits do not invalidate a result. Actual artifacts establish the current implementation state. Confirmed requirements establish the expected result.
3. Check remaining actions and prerequisites. Identify what can proceed, what you can verify independently, and what needs an explicit user decision or approval. Identify the step each blocker affects and what would clear it.

## Resume work

1. Run the continuation check. If project memory is missing, recover the task from existing project documents, relevant accessible chats, and actual artifacts. If the worktree differs, locate the original working location and preserve existing changes. If work can safely continue in the current worktree, state the evidence. Ask the user to choose if multiple plausible tasks would lead to materially different work. A completed or paused task needs an explicit instruction to resume it.
2. Carry out the first applicable and authorized step whose prerequisites are met, including independent rechecks. Keep work awaiting a decision or approval pending and proceed with independent, authorized work. Ask a focused question only when the existing evidence cannot resolve a gap that affects the next step's objective, scope, acceptance criteria, or authorization. Save the next meaningful checkpoint.
