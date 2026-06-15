---
name: writing-skills
description: Scaffolds and writes SKILL.md files or instruction blocks for new AI assistant capabilities. Use when the user wants to "teach" the AI assistant a new tool, library, or specific coding capability.
---

# Writing Skills

## Goal

To translate human domain expertise into discoverable, token-efficient skill structures using the progressive disclosure model, enabling AI assistants to use new tools, libraries, or workflows effectively.

## Process

### 1. Gather Requirements
Proactively ask the user:
- What task or domain does the skill cover?
- What are 2-3 specific use cases (triggers and expected outcomes)?
- Does it need executable scripts/tools or just instructions?
- Are there any reference materials or style guides to include?

### 2. Determine Location
EXPLICITLY ask the user: "Should this skill be **Workspace-specific** or **Global**?" Refer to the mapping below:

| AI Editor / Service | Workspace-Specific Skill Location | Global Skill Location |
| :--- | :--- | :--- |
| **Cursor** | `./.cursor/rules/` | `~/.cursorrules` |
| **Windsurf** | `./.windsurfrules` | `~/.windsurf/skills/` |
| **VS Code (GitHub Copilot)** | `./.github/copilot-instructions/` | N/A |
| **VS Code (Cline / Roo Code)** | `./.clinerules` | N/A |
| **Aider** | `./.aider.instructions.md` | `~/.aider.conf.yml` |
| **Gemini / Antigravity / IDX** | `./.agent/skills/<skill-folder>/` | `~/.gemini/antigravity/skills/<skill-folder>/` |

*Note: If the user does not specify, default to Workspace-specific and confirm in the final response.*

### 3. Draft the Skill Folder Structure
For modularity and progressive disclosure, structure the skill as a folder:
```
your-skill-name/
├── SKILL.md              # Required - main skill instructions
├── scripts/              # Optional - executable scripts (e.g., validate.py)
├── references/           # Optional - documentation/guides loaded as needed
└── assets/               # Optional - templates, configurations, or static assets
```
*Note: Do NOT include a `README.md` inside the skill folder itself (all documentation goes in `SKILL.md` or `references/`).*

### 4. Write `SKILL.md`

#### YAML Frontmatter
- **`name`**: kebab-case, gerund form (e.g. `managing-db`), matching the folder name.
- **`description`**: Format: `[What it does] + [When to use it/Triggers]`. Under 1024 characters.
- **Security & Restrictions**:
  - Do NOT use XML angle brackets (`<` or `>`) in the frontmatter.
  - Do NOT use reserved names containing "claude" or "anthropic".
- **Optional Fields**: E.g. `license` (MIT), `compatibility`, `allowed-tools` (restrict tool access), or custom `metadata` (author, version, mcp-server).

#### Body Instructions
- **Quick start**: A minimal working example.
- **Actionable Steps**: Keep instructions specific, clear, and bulleted. Use code blocks and exact commands.
- **Troubleshooting**: Document common error messages, causes, and solutions.
- **Progressive Disclosure**: Keep `SKILL.md` focused. Move detailed documentation exceeding 500 lines to `references/` or `examples/` and link to them.

---

## Template

Use this structure for `SKILL.md`:

```markdown
---
name: [gerund-name-in-kebab-case]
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

---

## Validation Checklist

Run through this list before presenting the skill:
- [ ] Folder and name field are kebab-case (no spaces/capitals).
- [ ] File is named exactly `SKILL.md`.
- [ ] Frontmatter has `---` delimiters, is under 1024 chars, and contains no `< >` tags.
- [ ] Trigger phrases cover obvious and paraphrased user requests.
- [ ] Instructions are concrete and actionable with validation steps.
- [ ] Common errors and troubleshoot steps are documented.
