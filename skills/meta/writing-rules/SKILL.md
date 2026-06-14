---
name: writing-rules
description: Defines project-level rules, styles, and context files (e.g., GEMINI.md, .windsurfrules, .cursorrules, .clinerules, .copilotrules, .aider.instructions.md, or .replitrules for editors/services like Cursor, Windsurf, VS Code, GitHub Copilot, Cline, Continue, Roo Code, Aider, Replit, Project IDX, and Gemini). Use when the user wants to set "global preferences," "coding standards," or "project context."
---

# Writing Rules

## Goal

To codify persistent project constraints and context into the AI assistant's context file/directory (e.g., `GEMINI.md`, `.windsurfrules`, `.cursorrules`, `.clinerules`, `.copilotrules`, `.aider.instructions.md`, `.replitrules`, `.continuerc`, `.github/copilot-instructions.md`), ensuring the AI assistant adheres to specific standards across all tasks.

## Instructions

1.  **Identify Scope**: Determine if the rule applies to the _User_ (Global) or the _Project_ (Local).
    - _Global_: E.g., `~/.gemini/GEMINI.md`, `~/.cursorrules`, `~/.windsurf/`, or equivalent global settings for Cursor, Windsurf, VS Code, GitHub Copilot, Cline, Continue, Roo Code, Aider, Replit, Project IDX, and Gemini.
    - _Project_: E.g., `./GEMINI.md`, `./.windsurfrules`, `./.cursorrules`, `./.clinerules`, `./.copilotrules`, `./.aider.instructions.md`, `./.replitrules`, `./.github/copilot-instructions.md`, or `./.cursor/rules/` (Project Root).
2.  **Focus on Essentials**: Do not copy entire frameworks. Point to existing documentation files if possible.
3.  **Structure**:
    - **Project Overview**: What is this repo?
    - **Tech Stack**: Strict versions (e.g., "Java 17", "React 18").
    - **Style**: Link to linter configs rather than writing out rules text.
    - **Behavior**: "Always ask before deleting," "Prefer functional components."

## Template

```markdown
# Project Context

**App**: [App Name]
**Stack**: [Tech Stack]

## Rules

- **Style**: Follow `.eslintrc` strictly.
- **Tests**: All new features must include Jest tests.
- **Security**: Never commit secrets or API keys.

## Critical Paths

- **Auth**: See `src/auth/README.md`
- **Deploy**: See workflow docs (e.g., `.agent/workflows/deploy.md`)
```
