# Codex Skills

A personal collection of Codex Skills that turn reusable collaboration rules into explicitly invoked workflows.

## Installation

Copy the required Skill folder into the Codex Skills directory:

```text
~/.codex/skills/
```

Then invoke it explicitly in a conversation with `$skill-name`.

## Included Skills

### `just-do-it`

Turns a new project or feature request into a minimum delivery blueprint.

It includes only what is necessary to satisfy the requirement and verify completion:

- Requirement boundary and definition of complete
- Requirement-to-solution-to-acceptance trace
- Minimum scope and explicit exclusions
- Required technical route
- Mermaid system and core-flow diagrams
- Minimum implementation sequence and acceptance checks

This Skill does not create project files or begin implementation unless the user explicitly asks.

Usage:

```text
$just-do-it <your requirement>
```

### `record-project-handoff`

Maintains daily development logs and a current handoff record for an ongoing project.

It relies on actual project files, the authoritative guide, real test results, and explicit user decisions. It clearly distinguishes:

- Verified complete
- User confirmed
- Shown but not created
- Planned
- Deprecated
- Pending confirmation
- Tests not run

Before writing any record, the Skill shows the complete proposed content and waits for one explicit authorization.

Usage:

```text
$record-project-handoff <record or handoff request>
```

## Design Principles

- Skills are explicitly invoked by default and do not intervene in unrelated work.
- Actual files and test evidence take precedence over conversational plans.
- Show complete proposed file content and obtain explicit authorization before writing.
- Keep scope minimal; reuse must not introduce unrelated process or infrastructure.
- Respond in the language of the user's latest substantive request.
