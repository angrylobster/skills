---
name: writing-workflows
description: Designs and writes structured workflow checklists or plan artifacts. Use when the user asks to "define a process," "create a roadmap," "create a workflow", or "standardize a task" (e.g., release cycles, migrations).
---

# Writing Workflows

## Goal

To translate loose human requirements into rigid, deterministic checklists (Workflows) that AI assistants or humans can execute reliably.

## Instructions

1.  **Analyze the Process**: Determine if the task is "High Freedom" (creative) or "Low Freedom" (strict compliance).
    - _High Freedom_: Use broad phases (e.g., "Phase 1: Research").
    - _Low Freedom_: Use exact command strings and file paths.
2.  **Structure**: Create a markdown file (saved to the tool-specific workflows directory or `.agent/workflows/`) using the **Checklist Pattern**.
    - **Gemini / Antigravity / IDX**: Saved under `./.agent/workflows/` or `.gemini/` directories.
    - **Cursor**: Saved under `./.cursor/rules/` or in the project root.
    - **Windsurf / VS Code / Other**: Saved in custom instruction paths or root files.
3.  **Define Inputs/Outputs**: Clearly state what artifacts (files, data) are required to start and what is produced at the end.
4.  **Error Handling**: For critical steps, add "If/Then" fallback instructions.

## Template to Use

Always use this structure for new workflows:

```markdown
# [Workflow Name]

**Trigger**: [When to run this]
**Role**: [Who executes this? e.g., Release Manager AI Assistant]

## Prerequisites

- [ ] [Requirement 1]

## Execution Steps

1. **[Step Name]**
   - Command: `[Exact Command]`
   - Validation: [How to check success]

2. **[Step Name]**
   - ...
```

## Constraints

- **Do not embed** complex logic inside a single step; break it down.
- **Do save** new workflows to `.agent/workflows/` (or equivalent AI tool directory) so they are discoverable.
- **Do use** **kebab-case** for all workflow filenames and folders (e.g., `release-cycle.md`).
- **Do include** a "Validation" step at the end of the workflow.
