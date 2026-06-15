---
name: writing-rules
description: Defines project-level rules, styles, and context files (e.g., .cursorrules, GEMINI.md) for various AI editors and services. Use when the user wants to set "global preferences," "coding standards," or "project context."
---

# Writing Rules

## Goal

To codify persistent project constraints and context into the AI assistant's context file or directory, ensuring the AI assistant adheres to specific standards across all tasks.

## Instructions

1.  **Identify Scope**: Determine if the rule applies to the _User_ (Global) or the _Project_ (Local). Refer to the configuration mapping below for typical files and directories:

    | AI Editor / Service | Global Configuration | Project-level Configuration |
    | :--- | :--- | :--- |
    | **Cursor** | `~/.cursorrules` | `./.cursorrules`, `./.cursor/rules/` |
    | **Windsurf / Cascade** | `~/.codeium/windsurf/skills/` | `./.windsurfrules`, `./.windsurf/skills/` |
    | **Claude / Claude Code** | `~/.claude/skills/` | `./.claude/skills/` |
    | **VS Code (GitHub Copilot)** | N/A | `./.github/copilot-instructions.md` |
    | **VS Code (Cline / Roo Code)** | N/A | `./.clinerules` |
    | **VS Code (Continue)** | N/A | `./.continuerc` |
    | **Aider** | `~/.aider.conf.yml` | `./.aider.instructions.md` |
    | **Replit** | N/A | `./.replitrules` |
    | **Gemini / Antigravity / IDX** | `~/.gemini/GEMINI.md` | `./GEMINI.md` |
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
