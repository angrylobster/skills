---
name: writing-workflows
description: Designs and writes structured workflow checklists or plan artifacts. Use when the user asks to "define a process," "create a roadmap," "create a workflow", or "standardize a task" (e.g., release cycles, migrations). Applicable across AI assistants (e.g., Cursor, Windsurf, VS Code, GitHub Copilot, Cline, Continue, Roo Code, Aider, Replit, Project IDX, and Gemini).
---

# Writing Workflows

## Goal

To translate loose human requirements into rigid, deterministic checklists (Workflows) that AI assistants (e.g., Cursor, Windsurf, VS Code, GitHub Copilot, Cline, Continue, Roo Code, Aider, Replit, Project IDX, Gemini, etc.) or humans can execute reliably.

## Instructions

1.  **Analyze the Process**: Determine if the task is "High Freedom" (creative) or "Low Freedom" (strict compliance).
    - _High Freedom_: Use broad phases (e.g., "Phase 1: Research").
    - _Low Freedom_: Use exact command strings and file paths.
2.  **Structure**: Create a markdown file (saved to `.agent/workflows/` or tool-specific directory) using the **Checklist Pattern**.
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
