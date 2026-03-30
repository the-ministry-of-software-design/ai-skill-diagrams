# Mermaid Reference

## Table of Contents
- [Sequence Diagrams](#sequence-diagrams)
- [Flowcharts (Activity Diagram Alternative)](#flowcharts)
- [C4 Diagrams](#c4-diagrams)
- [Timeline Diagrams](#timeline-diagrams)
- [General Syntax Notes](#general-syntax-notes)

---

## Sequence Diagrams

**Documentation**: https://mermaid.js.org/syntax/sequenceDiagram.html

### Complete Example

```mermaid
sequenceDiagram
    title Order Processing

    participant C as Customer
    participant W as Web App
    participant API as API Server
    participant DB as Database

    C->>W: Place order
    activate W

    W->>API: POST /orders
    activate API

    API->>DB: INSERT order
    activate DB
    DB-->>API: order_id
    deactivate DB

    API-->>W: 201 Created
    deactivate API

    W-->>C: Order confirmation
    deactivate W
```

### Key Syntax Rules

**Declaration**: starts with `sequenceDiagram` on its own line.

**Participants**:
- `participant ID as "Display Name"` — declare with alias
- `actor ID as "Display Name"` — stick figure instead of box
- Declaration order = display order (left to right)
- Undeclared participants appear in order of first use

**Arrow types**:
- `->>` solid line with arrowhead (synchronous)
- `-->>` dotted line with arrowhead (response/return)
- `-x` solid line with cross (async, no response expected)
- `--x` dotted line with cross
- `-)` solid line with open arrow (async)
- `--)` dotted line with open arrow

**Auto-numbering**: add `autonumber` on its own line after `sequenceDiagram` to automatically number every message. When you use `autonumber`, do **not** also write numbers in the message labels themselves (e.g., don't write `"1. Login request"` — just write `"Login request"`). Writing numbers in both places results in doubled numbering like `1: 1. Login request`.

**Activation** (lifeline bars):
- `activate ID` / `deactivate ID` — explicit
- Shorthand: `A->>+B: msg` activates B; `B-->>-A: reply` deactivates B
- Every `activate` must have a matching `deactivate` on the same participant. You cannot `deactivate` a participant that isn't currently active — this causes a rendering error. After writing the diagram, walk through it and track which participants are active at each step to verify all pairs match.

**Grouping** (boxes around messages):
```
alt condition
    A->>B: message
else other condition
    A->>C: message
end
```
Available groups: `alt`/`else`, `opt`, `loop`, `par`/`and`, `critical`/`option`, `break`, `rect` (visual grouping with color)

**Notes**:
```
note left of A: text
note right of B: text
note over A,B: shared note
```

### Common Pitfalls

1. **Unbalanced activation** — every `activate` needs a matching `deactivate` on the same participant. Deactivating a participant that isn't active causes a rendering error. Walk through the diagram and track active state per participant to verify.
2. **Manual numbering** — don't put step numbers in message labels (e.g., `"1. Login"`). Use `autonumber` instead — it's maintained automatically if you add or reorder steps.
3. **Participant order** — if you don't declare participants explicitly, they appear in first-use order which may not be what you want
4. **Semicolons** — Mermaid does NOT use semicolons at end of lines (unlike PlantUML)
5. **Indentation** — indentation is optional but recommended for readability; it has no syntactic meaning

---

## Flowcharts

**Documentation**: https://mermaid.js.org/syntax/flowchart.html

Mermaid flowcharts serve as the primary alternative to UML activity diagrams. They support decision nodes, subgraphs (swimlanes), and parallel paths.

### Complete Example

```mermaid
flowchart TD
    A([Start]) --> B[Receive Order]
    B --> C{Payment Verified?}

    C -->|Yes| D[Process Payment]
    C -->|No| E[Notify Customer]
    E --> F[Cancel Order]
    F --> Z([End])

    D --> G[Pick Items]
    D --> H[Generate Invoice]
    G --> I[Pack Order]
    H --> I

    I --> J{Domestic?}
    J -->|Yes| K[Ship Ground]
    J -->|No| L[Ship International]
    K --> M[Send Tracking]
    L --> M
    M --> Z
```

### Key Syntax Rules

**Direction** (after `flowchart`):
- `TD` or `TB` — top to bottom
- `LR` — left to right
- `RL` — right to left
- `BT` — bottom to top

**Node shapes**:
- `id[text]` — rectangle
- `id(text)` — rounded rectangle
- `id([text])` — stadium/pill shape
- `id[[text]]` — subroutine
- `id{text}` — diamond (decision)
- `id{{text}}` — hexagon
- `id[(text)]` — cylinder (database)
- `id((text))` — circle
- `id>text]` — asymmetric (flag)
- `id[/text/]` — parallelogram
- `id[\text\]` — reverse parallelogram
- `id[/text\]` — trapezoid
- `id[\text/]` — reverse trapezoid

**Connections**:
- `A --> B` — arrow
- `A --- B` — open link (no arrow)
- `A -.-> B` — dotted arrow
- `A ==> B` — thick arrow
- `A -->|label| B` — labeled arrow
- `A -- label --> B` — alternative label syntax

**Subgraphs** (for swimlanes or grouping):
```
subgraph "Group Name"
    direction LR
    A --> B
end
```

**Styling**:
```
classDef highlight fill:#f9f,stroke:#333,stroke-width:2px
class A,B highlight
```

Or inline: `style A fill:#bbf,stroke:#333`

### Common Pitfalls

1. **Reserved word `end`** — lowercase `end` as a node ID breaks the diagram. Use `End`, `END`, or a different name
2. **Node IDs starting with `o` or `x`** — can conflict with link syntax; capitalize or prefix with a letter
3. **Special characters in labels** — use quotes: `A["Label with (parens)"]`
4. **Subgraph nesting** — supported but can get confusing; keep nesting shallow
5. **No loop construct** — unlike PlantUML activity diagrams, there's no built-in loop; represent loops with back-edges (`G --> C`)

---

## C4 Diagrams

**Documentation**: https://mermaid.js.org/syntax/c4.html

> **Important**: C4 diagrams in Mermaid are **experimental**. The syntax may change in future releases. For production C4 diagrams, consider Structurizr DSL instead.

### Complete Example

```mermaid
C4Context
    title System Context - Banking System

    Person(customer, "Banking Customer", "A customer of the bank")
    System(banking, "Internet Banking System", "Allows customers to manage accounts")
    System_Ext(email, "E-mail System", "Microsoft Exchange")
    System_Ext(mainframe, "Mainframe Banking System", "Stores core banking info")

    Rel(customer, banking, "Uses", "HTTPS")
    Rel(banking, email, "Sends emails", "SMTP")
    Rel(banking, mainframe, "Gets account info", "XML/HTTPS")
```

### Key Syntax Rules

**Diagram types**: `C4Context`, `C4Container`, `C4Component`, `C4Deployment`, `C4Dynamic`

**Elements**:
- `Person(id, "Name", "Description")`
- `System(id, "Name", "Description")` / `System_Ext()`
- `Container(id, "Name", "Technology", "Description")` / `Container_Ext()`
- `Component(id, "Name", "Technology", "Description")` / `Component_Ext()`
- `SystemDb()`, `ContainerDb()`, `SystemQueue()`, `ContainerQueue()`

**Boundaries**:
- `System_Boundary(id, "Label") { ... }` — not supported the same way as PlantUML; use container grouping
- `Boundary(id, "Label") { ... }`

**Relationships**:
- `Rel(from, to, "Label")` or `Rel(from, to, "Label", "Technology")`
- `BiRel(from, to, "Label")` — bidirectional

**Layout**:
- `UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")` — control shapes per row

### Common Pitfalls

1. **Experimental status** — the syntax is not finalized and may break between Mermaid versions
2. **Limited layout control** — element position depends on declaration order; no explicit directional hints like PlantUML's `Rel_D()`
3. **Fixed styling** — CSS customization is limited compared to other Mermaid diagram types
4. **No include mechanism** — unlike PlantUML, there's no `!include` for C4 libraries; the macros are built into Mermaid's C4 parser

---

## Timeline Diagrams

**Documentation**: https://mermaid.js.org/syntax/timeline.html

### Complete Example — Without Sections

Most timelines don't need sections. Each time label becomes a column, and events stack underneath it:

```mermaid
timeline
    title Product Roadmap 2024
    Q1 - Research & Prototyping : Requirements gathering : Stakeholder interviews
    Q2 - Development : Core features : Integration testing : Security audit
    Q3 - Beta Launch : Public beta : User feedback collection
    Q4 - GA Release : General availability : Marketing campaign
```

### Complete Example — With Sections

Use sections only when you have multiple time columns that logically group together under a shared heading. Sections add a visual grouping bar across columns:

```mermaid
timeline
    title Project Roadmap 2024

    section H1 - Build Phase
        January : Requirements gathering : Stakeholder interviews
        February : Architecture design : Tech stack selection
        March : MVP development begins
        April : Core features complete
        May : Integration testing
        June : Beta release

    section H2 - Launch Phase
        July : Public launch : Marketing campaign
        August : User feedback collection
        September : V1.1 release with improvements
```

### Key Syntax Rules

**Declaration**: starts with `timeline` on its own line.

**Title**: `title My Timeline Title`

**Events**: `TimeLabel : Event1 : Event2 : Event3`
- Multiple events per time period are separated by `:`
- Each event gets its own card in the rendered output
- Time labels can be any string (dates, phase names, version numbers, etc.)

**Sections** (optional grouping):
```
section Section Name
    Time Label : Event 1 : Event 2
```
Sections are for grouping multiple time columns under a shared heading. Don't use a section if it would only contain one time column — that just adds visual clutter. If each time period is its own section, skip sections entirely and use descriptive time labels instead (e.g., `Q1 - Research & Prototyping`).

### Common Pitfalls

1. **Overusing sections** — if each section contains only one time column, remove the sections and put the context in the time label instead
2. **Colons in text** — colons are delimiters; if your event text contains a colon, it will be split into separate events
3. **Order matters** — time periods render left-to-right in declaration order
4. **No customization** — limited styling options; each section gets auto-assigned colors
5. **Line breaks** — use `<br>` for multi-line event text

---

## General Syntax Notes

### Rendering Environments
Mermaid renders natively in:
- GitHub markdown (in ` ```mermaid ` code blocks)
- GitLab markdown
- Notion
- VS Code (with Mermaid extension)
- Obsidian
- Many documentation platforms (Docusaurus, MkDocs with plugin, etc.)

### Online Editor
https://mermaid.live/ — paste code and see live preview

### Directives (Global Configuration)
```
%%{init: {'theme': 'dark', 'themeVariables': {'primaryColor': '#ff6'}}}%%
```
Place at the top of the diagram. Available themes: `default`, `dark`, `forest`, `neutral`.

### Comments
```
%% This is a comment
```

### File Extension
Save as `.mermaid` or `.mmd`. For embedding in markdown, use a fenced code block with `mermaid` language tag.

### CLI Rendering
```bash
npx @mermaid-js/mermaid-cli mmdc -i input.mmd -o output.png
```
Or for SVG: `-o output.svg`
