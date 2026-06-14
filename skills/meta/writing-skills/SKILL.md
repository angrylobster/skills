---
name: writing-skills
description: Scaffolds and writes SKILL.md files for new AI assistant capabilities. Use when the user wants to "teach" the AI assistant (e.g., Cursor, Windsurf, VS Code, GitHub Copilot, Cline, Continue, Roo Code, Aider, Replit, Project IDX, and Gemini) a new tool, library, or specific coding capability.
---

# Writing Skills

## Goal

To create discoverable, token-efficient `SKILL.md` files or rule definitions that enable the AI assistant to use new tools or libraries effectively.

## Instructions

1.  **Determine Location**:
    - **Step 1**: EXPLICITLY ask the user: "Should this skill be **Workspace-specific** (this project only) or **Global** (all projects)?"
      - _Workspace_: e.g., `<workspace-root>/.agent/skills/<skill-folder>/`, `<workspace-root>/.github/copilot-instructions/`, `<workspace-root>/.cursor/rules/`, `<workspace-root>/.clinerules`, `<workspace-root>/.aider.instructions.md`
      - _Global_: e.g., `~/.gemini/antigravity/skills/<skill-folder>/`, `~/.windsurf/skills/`, `~/.cursorrules`, `~/.aider.conf.yml`
    - **Step 2**: If the user didn't specify, ASSUME Workspace-specific but confirm in the final response.
2.  **Naming**: ALWAYS use **kebab-case** for the skill folder (e.g., `managing-db`, `refactoring-css`). Use the gerund form.
3.  **Description is Key**: Write a "Trigger Description" in the third person. It must contain the specific keywords the AI assistant needs to "read" or "hear" to activate the skill.
    - e.g., _Bad_: "I help with SQL."
    - e.g., _Good_: "Executes read-only SQL queries to debug data states. Use when debugging or validating migrations."
4.  **Progressive Disclosure**:
    - If the skill is < 500 lines, keep it in one `SKILL.md`.
    - If > 500 lines or requires multiple examples, split reference data into `reference.md` OR create an `examples/` directory with individual documentation files and link to them
5.  **Validation Loop**: Every skill MUST include a "Validation" section (e.g., "Run linter", "Check build").

## Template

```markdown
---
name: [gerund-name]
description: [Third-person trigger description]
---

# [Title]

## Instructions

- [Step 1]
- [Step 2]

## Constraints

- [Do not X]

## Examples

**Input**: [User Prompt]
**Output**: [AI Assistant Action]
```

## Constraints

- _Do not_ use AI vendor or product names in the skill name.
- _Do not_ use first-person ("I will") in descriptions.
