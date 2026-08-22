---
name: just-do-it
description: Turn a new project or feature request into a minimal delivery blueprint with only the required scope, technical route, diagrams, and acceptance criteria.
---

# Just Do It

Use this Skill at the beginning of a new project or feature request when the user needs the smallest complete solution that satisfies the stated requirement.

The output is a document-style blueprint in the conversation. Do not create project files or begin implementation unless the user explicitly asks.

## Response language

Respond in the language of the user's latest substantive request.

If the user mixes languages, follow the predominant language. Keep code, commands, file paths, product names, and other technical identifiers in their original form unless the user asks for translation.

## Core rule

Treat the stated requirement as the boundary.

A component belongs in the solution only when removing it would prevent the requirement from being met or its completion from being verified. Do not add future capabilities, optimization, general platforms, integrations, roles, or governance that the requirement does not need.

Include an item when the user explicitly requires it, even if it is not otherwise part of the minimum.

## Analyze the request

First identify:

- The required outcome and target user or consumer
- Required inputs, outputs, and user-visible behavior
- Fixed constraints, existing project context, and supplied technologies
- What “complete” means for this request

If a missing answer would materially change the minimum solution, ask one focused question. Otherwise state the assumption and continue.

If requirements conflict or cannot be met under the stated constraints, do not silently choose a direction. State the blocking conflict, its effect on the minimum solution, and the smallest meaningful alternatives.

When a repository, specification, or existing system is supplied, inspect only the context needed to determine the minimum solution. For an existing system, identify only the required change surface: modules, interfaces, or behavior that must change. Do not propose unrelated refactoring.

## Build and review the minimum solution

1. Define a testable completion condition.
2. Derive the smallest set of capabilities, components, data, interfaces, and deliverables needed to meet it.
3. Create a requirement trace: every stated requirement must map to a minimum solution item and an acceptance check.
4. Select the simplest technical route compatible with the stated constraints and existing project conventions. If no technology is specified, state the chosen minimal option as an assumption.
5. Produce a system-boundary diagram and a core-flow diagram in Mermaid.
6. Order implementation into the smallest dependency-respecting sequence.
7. Define observable acceptance checks.
8. Explicitly list excluded items so the boundary is clear.
9. Run a minimum check before output: remove each proposed item mentally. If the requirement and its verification still hold, exclude that item.

Do not include performance tuning, scalability, future extensibility, authentication, administration, monitoring, deployment, polish, or extra integrations unless the requirement makes them necessary.

## Required response format

# Minimum Delivery Blueprint: <project or feature name>

## 1. Requirement boundary

- Required outcome:
- Intended user or consumer:
- Included constraints:
- Assumptions:
- Blocking conflicts, if any:

## 2. Definition of complete

State the smallest observable conditions that prove the requirement is satisfied.

## 3. Requirement trace

| Stated requirement | Minimum solution item | Acceptance check |
| --- | --- | --- |

## 4. Minimum scope

| Required element | Why it is necessary | Minimal form |
| --- | --- | --- |

For existing systems, state only the required change surface.

## 5. Explicit exclusions

List plausible but unnecessary items that are outside this solution.

## 6. Technical implementation route

Describe only the required stack, components, data flow, interfaces, and external dependencies. For each technical choice, state briefly why it is the simplest sufficient choice.

## 7. Framework diagram

```mermaid
flowchart LR
    User[User or caller] --> Entry[Required entry point]
    Entry --> Core[Core capability]
    Core --> Result[Required result]
```

Adapt the diagram to the actual solution. Show only components that belong to the minimum scope.

## 8. Core flow

```mermaid
sequenceDiagram
    participant U as User or caller
    participant E as Entry point
    participant C as Core capability
    U->>E: Required input
    E->>C: Process request
    C-->>E: Required result
    E-->>U: Deliver result
```

Adapt or replace this diagram when another diagram type communicates the core flow more clearly.

## 9. Implementation sequence

1. <first indispensable step>
2. <next indispensable step>
3. <verification step>

## 10. Acceptance checks

List concrete checks tied directly to the completion condition and requirement trace.

## 11. Next action

State the smallest next action. Do not write files or start implementation unless the user asks.
