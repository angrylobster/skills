---
name: write-skills
description: Scaffolds and writes SKILL.md files or instruction blocks for new AI assistant capabilities. Use when the user wants to "teach" the AI assistant a new tool, library, or specific coding capability.
---

# Write Skills

## Quick Start

To create a new skill, generate a folder named after the skill in the workspace's skill directory (using present-tense kebab-case, e.g. `write-skills`), and create a `SKILL.md` file inside it using the prescribed template.

## Workflows

1. **Gather Requirements**
   - Command: Ask the user about the skill's target task or domain, 2-3 specific use cases, whether it needs executable scripts, and any style guides or reference materials.
   - Validation: Ensure you have all necessary context before proceeding.

2. **Determine Location**
   - Command: Ask the user if the skill should be workspace-specific or global, and locate the directory based on the mapping below:

     | Agent | Workspace-Specific | Global |
     | :--- | :--- | :--- |
     | **Cursor** | `./.cursor/rules/` | `~/.cursorrules` |
     | **Windsurf / Cascade** | `./.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
     | **Claude / Claude Code** | `./.claude/skills/` | `~/.claude/skills/` |
     | **VS Code (GitHub Copilot)** | `./.github/copilot-instructions/` | N/A |
     | **Gemini Antigravity** | `./.gemini/skills/`<br>`./.agents/skills/` | `~/.gemini/skills/`<br>`~/.agents/skills/` |
     | **Codex** | `./.codex/skills/`<br>`./.agents/skills/` | `~/.codex/skills/`<br>`~/.agents/skills/` |

   - Validation: If the user does not specify, default to workspace-specific and confirm in the final response.


3. **Draft the Folder Structure**
   - Command: Create the folder structure for the skill:
     ```
     your-skill-name/
     ├── SKILL.md              # Required - main skill instructions
     ├── scripts/              # Optional - executable scripts
     ├── references/           # Optional - documentation/guides
     └── assets/               # Optional - templates/configurations
     ```
   - Validation: Verify that there is no `README.md` file in the folder (use `SKILL.md` or `references/` for all documentation).

4. **Write SKILL.md**
   - Command: Populate `SKILL.md` using the template below. Ensure the frontmatter is under 1024 characters, uses no angle brackets, and the name matches the folder in present-tense kebab-case (e.g. `manage-db` not `managing-db`).
   - Validation: Run through the Validation Checklist below before presenting the skill.

## Constraints

- _Do not_ use AI vendor or product names in the skill name.
- _Do not_ use first-person ("I will", "we will") in descriptions.
- _Do not_ use XML angle brackets (`<` or `>`) in the frontmatter.
- _Do not_ use reserved names.
- _Do not_ include a `README.md` inside the skill folder itself.

## Examples

**Input**: "Teach me how to run test coverage checks on this Python project."
**Output**:
Identifies the domain and creates the workspace-specific directory `skills/check-coverage/` and writes `skills/check-coverage/SKILL.md` with:
```markdown
---
name: check-coverage
description: Runs test coverage reports for Python projects and highlights untested lines. Use when the user asks to "check test coverage", "run coverage", or "show coverage report".
---

# Check Coverage
...
```

## Troubleshooting

- **Error**: "Folder and name field are not in present-tense kebab-case"
  - **Cause**: Folder name or frontmatter `name` uses spaces, capitals, or present participle (e.g., `writing-skills` or `Write Skills`).
  - **Solution**: Rename the folder and change the frontmatter `name` to present-tense kebab-case (e.g., `write-skills`).
- **Error**: "Skill description contains XML tags and fails validation"
  - **Cause**: Using `<` or `>` in the frontmatter description.
  - **Solution**: Replace angle brackets with quotes or descriptive text.

## Validation Checklist

Run through this list before presenting the skill:
- [ ] Folder and name field are present-tense kebab-case (no spaces/capitals/present-participle).
- [ ] File is named exactly `SKILL.md`.
- [ ] Frontmatter has `---` delimiters, is under 1024 chars, and contains no `< >` tags.
- [ ] Trigger phrases cover obvious and paraphrased user requests.
- [ ] Instructions are concrete and actionable with validation steps.
- [ ] Common errors and troubleshoot steps are documented.

## Template

Use this structure for `SKILL.md`:

```markdown
---
name: [present-tense-name-in-kebab-case]
description: [What it does]. Use when user asks to [trigger conditions].
---

# [Title]

## Quick Start

[Minimal working example or fast command]

## Workflows

1. **[Step Name]**
   - Command: `[Exact Command]`
   - Validation: [How to verify success]

2. **[Step Name]**
   - ...

## Constraints

- _Do not_ use AI vendor or product names in the skill name.
- _Do not_ use first-person ("I will") in descriptions.

## Examples

**Input**: [User Prompt]
**Output**: [AI Assistant Action]

## Troubleshooting

- **Error**: [Common error message]
  - **Cause**: [Why it happens]
  - **Solution**: [How to fix]
```

## References

- **Cursor Rules:** [Cursor Context Docs](https://docs.cursor.com/context/rules-for-ai)
- **Windsurf / Cascade Skills:** [Devin Cascade Skills Docs](https://docs.devin.ai/desktop/cascade/skills)
- **Claude Code Skills:** [Claude Code Skills Docs](https://code.claude.com/docs/en/skills)
- **Gemini Antigravity / Agent Skills Spec:** [Agent Skills Specification](https://agentskills.io/home)
- **Codex Skills:** [OpenAI Skills GitHub Repository](https://github.com/openai/skills)
