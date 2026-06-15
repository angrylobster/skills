---
name: write-skills
description: Scaffolds and writes SKILL.md files or instruction blocks for new AI assistant capabilities. Use when the user wants to "teach" the AI assistant a new tool, library, or specific coding capability.
---

# Write Skills

## Goal

To translate human domain expertise into discoverable, token-efficient skill structures using the progressive disclosure model, enabling AI assistants to use new tools, libraries, or workflows effectively.

## Workflows

### 1. Gather Requirements
Proactively ask the user:
- What task or domain does the skill cover?
- What are 2-3 specific use cases (triggers and expected outcomes)?
- Does it need executable scripts/tools or just instructions?
- Are there any reference materials or style guides to include?

### 2. Determine Location
EXPLICITLY ask the user: "Should this skill be **workspace-specific** or **global**?". Determine the file location based on the mapping below:

| Agent | Workspace-Specific | Global |
| :--- | :--- | :--- |
| **Cursor** | `./.cursor/rules/` | `~/.cursorrules` |
| **Windsurf / Cascade** | `./.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| **Claude / Claude Code** | `./.claude/skills/` | `~/.claude/skills/` |
| **VS Code (GitHub Copilot)** | `./.github/copilot-instructions/` | N/A |
| **Gemini Antigravity** | `./.gemini/skills/`<br>`./.agents/skills/` | `~/.gemini/skills/`<br>`~/.agents/skills/` |
| **Codex** | `./.codex/skills/`<br>`./.agents/skills/` | `~/.codex/skills/`<br>`~/.agents/skills/` |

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
- **Compulsory**: Must include a `name` and `description`.
  - **`name`**: kebab-case, gerund form (e.g. `managing-db`), matching the folder name, written in present tense and not present participle (e.g. `manage-db` not `managing-db`)
  - **`description`**: Under 1024 characters. This is the only field the agent uses to decide whether to load the skill.
- **Relevance**: Give enough information so the agent can match the skill to user requests (capability details, trigger contexts, file types, keywords).
- **Format**: Must be written in the third person, describing what the skill does and when/why to use it (specific keywords, contexts, file types).
- **Good Example**:

  ```
  Extracts text and tables from PDF files, fills forms, and merges documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
  ```
- **Bad Example**:

  ```
  Helps with documents.
  ```
- **Security & Restrictions**:
  - Do NOT use XML angle brackets (`<` or `>`) in the frontmatter.
  - Do NOT use reserved names.
- **Optional Fields**: `license` (MIT), `compatibility`, `allowed-tools` (restrict tool access), or custom `metadata` (e.g. author, version, mcp-server).

#### Body Instructions
- **Quick Start**: A minimal working example or fast command to get started.
- **Workflows**: Step-by-step, actionable instructions. Define exact commands, inputs, and validation checks for each step.
- **Constraints**: Explicit boundaries, operational limits, or security restrictions.
- **Examples**: Clear input prompts and corresponding expected agent actions or outputs.
- **Troubleshooting**: Common failure states, error messages, causes, and resolution steps.
- **Progressive Disclosure**: Keep `SKILL.md` focused. Move detailed guides or extensive examples exceeding 500 lines to the `references/` or `examples/` directory and link to them.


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

---

## References

- **Cursor Rules:** [Cursor Context Docs](https://docs.cursor.com/context/rules-for-ai)
- **Windsurf / Cascade Skills:** [Devin Cascade Skills Docs](https://docs.devin.ai/desktop/cascade/skills)
- **Claude Code Skills:** [Claude Code Skills Docs](https://code.claude.com/docs/en/skills)
- **Gemini Antigravity / Agent Skills Spec:** [Agent Skills Specification](https://agentskills.io/home)
- **Codex Skills:** [OpenAI Skills GitHub Repository](https://github.com/openai/skills)
