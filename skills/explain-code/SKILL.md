****---
name: explain-code
description: Explains codebases, modules, or functions by generating structured, layered explanations and architecture diagrams. Use when the user asks to "explain this code", "walk me through this", "what does this module do", "how does this work", or "onboard me to this codebase".
---

# Explain Code

## Quick Start

When asked to explain code, first identify the scope (system, module, or function), read the target files to understand their architecture/flow, and produce a layered explanation with a plain-language summary, a Mermaid diagram (for system/module level), and an execution-flow-ordered walkthrough.

## Workflows

1. **Determine Scope**
   - Command: Identify the level of explanation needed (System-level, Module-level, or Function-level).
   - Validation: If the scope is ambiguous or undefined, default to module-level and offer to go deeper.

2. **Read the Code**
   - Command: Read the target files to identify:
     - Entry points (where execution starts)
     - Key dependencies (external modules, services, databases)
     - Public API/interfaces exposed to callers
     - Architectural/design patterns (e.g. event-driven, MVC, middleware pipeline)
     - Existing documentation (docstrings, README, comments)
   - Validation: Ensure all referenced files and dependent modules are read before explaining. Do not rely on assumptions.

3. **Produce the Structured Explanation**
   - Command: Draft the explanation using the following structure:
     - **Summary**: A 2-3 sentence plain-language explanation of what the code does and why it exists.
     - **Architecture Diagram**: A Mermaid diagram (for system/module level) showing relationships and data flow.
     - **Walkthrough**: A step-by-step walkthrough ordered by execution flow (not alphabetically). For each item, describe:
       - *What it does*: 1-sentence summary.
       - *How it works*: Key logic details in plain language.
       - *Why it matters*: How it fits into the overall system.
     - **Key Design Decisions**: Highlight non-obvious choices and rationales.
   - Validation: Verify that no raw code is dumped, that the walkthrough order matches execution flow, and that all descriptions focus on intent over syntax.

4. **Offer Next Steps**
   - Command: Present the explanation and prompt the user with clear next steps:
     - "Want me to go deeper into [specific function/module]?"
     - "Want me to diagram the data flow for [specific scenario]?"
     - "Want me to find the tests for this code?"
   - Validation: Ensure the response ends with actionable follow-up questions.

## Constraints

- _Do not_ use AI vendor or product names in the skill name.
- _Do not_ use first-person ("I will", "we will") in descriptions.
- _Do not_ dump raw code back at the user. Explain intent, not syntax.
- _Do not_ go deeper than the user asked. Start high and offer to drill down.
- _Do not_ speculate about code behavior. Read the code first, and clearly state any ambiguities.
- _Do not_ skip the summary. Every explanation starts with a plain-language summary, even for small functions.

## Examples

**Input**: "What does the routing module do in this project?"

**Output**:
This module handles HTTP request routing, mapping incoming URLs to their respective handler functions, and applying middleware for authentication and logging.

```mermaid
graph LR
  Client[Client Request] --> Router[Router]
  Router --> Auth[Auth Middleware]
  Auth --> Handler[Handler Function]
```

### Walkthrough
1. **`main.py`**
   - *What it does*: Configures routing paths and links them to handler functions.
   - *How it works*: Uses FastAPI decorators (such as `@app.get`) to map HTTP requests to functions.
   - *Why it matters*: Serves as the primary entry point for all incoming network requests.
2. **`middleware.py`**
   - *What it does*: Implements cross-cutting concerns like logging and authentication.
   - *How it works*: Inspects incoming request headers and validates authentication tokens.
   - *Why it matters*: Ensures all endpoints are secure and logged before executing business logic.

### Key Design Decisions
- **FastAPI dependency injection**: Instead of manually wrapping handlers, we leverage FastAPI's dependency injection system (`Depends`) to reuse authentication logic across endpoints cleanly.

Would you like me to go deeper into how `middleware.py` performs authentication, or diagram the request-response flow for a specific endpoint?


## Troubleshooting

- **Error**: "Cannot determine the entry point of the codebase"
  - **Cause**: The codebase lacks standard entry point names (like `main.go`, `index.js`, `app.py`) or is a library.
  - **Solution**: Search for exports, setup/init functions, or check package/module manifest files (e.g. `package.json`, `go.mod`, `Cargo.toml`) to locate entry files or library entry configurations.
- **Error**: "Mermaid diagram rendering fails or syntax error"
  - **Cause**: Special characters (like parentheses, brackets, or quotes) are unquoted in nodes, or unsupported syntax was used.
  - **Solution**: Quote labels containing special characters, e.g. `id["Label (Extra Info)"]` instead of `id[Label (Extra Info)]`, and keep diagram nodes clean and syntax-compliant.
- **Error**: "Explanation is too long or overwhelming for the user"
  - **Cause**: Attempting to explain all details of a large codebase in a single step.
  - **Solution**: Present a high-level overview first, and then prompt the user to drill down into specific areas using the next steps.
