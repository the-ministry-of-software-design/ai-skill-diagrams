---
name: diagrams-as-code
description: "Guide for generating diagrams-as-code in PlantUML, Mermaid, and Structurizr DSL. Use this skill whenever the user wants to create, edit, or convert any kind of diagram using code — including sequence diagrams, activity diagrams, flowcharts, C4 architecture diagrams, timelines, class diagrams, ERDs, state machines, deployment diagrams, or any other visual diagram expressed as text. Trigger on mentions of 'diagram', 'PlantUML', 'Mermaid', 'Structurizr', 'C4', 'sequence diagram', 'flowchart', 'architecture diagram', 'diagram as code', or when the user describes a system, flow, or process and wants it visualized. Also trigger when the user has an existing diagram file (.puml, .mmd, .dsl) they want modified or converted."
---

# Diagrams as Code

This skill helps you generate accurate, well-structured diagrams using code-based diagramming tools. It covers three frameworks — PlantUML, Mermaid, and Structurizr DSL — each with different strengths.

## Workflow

Follow these steps for every diagram request:

1. **Understand what needs to be diagrammed** — clarify the subject, scope, and audience
2. **Choose the diagram type** — sequence, activity, C4, timeline, etc.
3. **Select the framework** — use the decision matrix below
4. **Read the relevant reference file** — load the framework-specific syntax guide before writing any code
5. **Generate the diagram code** — follow the syntax rules in the reference file
6. **Verify the syntax** — check against the rules and common pitfalls in the reference
7. **Render a preview** — produce a visual output so the user can see the result

## Framework Selection

The right framework depends on the diagram type and the user's context. Use this matrix:

### When only one framework fits well

| Diagram Type | Use | Why |
|---|---|---|
| Activity / workflow with complex branching | **PlantUML** | Native activity diagram support with conditionals, loops, partitions |
| Timing / signal state diagrams | **PlantUML** | Dedicated timing diagram type with robust/concise/binary/analog participants |

For these, go ahead and use the recommended framework without asking.

### C4 architecture diagrams — always ask the user

When the user requests a C4 diagram (system context, container, component, or deployment) but has **not** specified which framework to use, you must present all three options with their pros and cons and let the user choose. Here's what to tell them:

**Structurizr DSL**
- Pros: Purpose-built for C4. You define the architecture as a model and generate multiple views (context, container, component, deployment) from one source file. Changes propagate automatically across views. Supports deployment diagrams and dynamic views (sequence-style) natively. The most architecturally rigorous option.
- Cons: Requires a separate tool to render (Structurizr Lite, the online editor, or the CLI). Not embeddable in markdown. Smaller community than PlantUML.

**PlantUML with C4 library**
- Pros: Mature C4 support via the C4-PlantUML standard library. Rich styling with skinparams, directional relationship hints (`Rel_D`, `Rel_L`), and layout control. Large ecosystem — renders in VS Code, IntelliJ, CI pipelines, and many documentation tools. Good choice if the project already uses PlantUML.
- Cons: Each diagram is standalone (no shared model across views — if a relationship changes, you update each diagram separately). More verbose syntax than Structurizr.

**Mermaid C4**
- Pros: Renders natively in GitHub, GitLab, Notion, and many markdown viewers — no extra tooling needed. Simplest setup.
- Cons: **Experimental** — the C4 syntax is not finalized and may change or break between Mermaid versions. Limited layout control (element position depends on declaration order). Fixed styling with minimal customization. Not recommended for production architecture documentation that needs to stay stable.

If the user has already specified a framework (e.g., "make me a C4 diagram in PlantUML"), skip this step and use what they asked for.

### When multiple frameworks work (non-C4)

When a diagram type below applies and the user hasn't specified a framework, **always ask them to choose before writing any code**. Use the `AskUserQuestion` tool to present the options. The table below is the information to share with the user — it's not a decision guide for you to pick from.

| Diagram Type | Available Frameworks | Trade-offs |
|---|---|---|
| Sequence diagrams | Mermaid or PlantUML | **Mermaid**: simple syntax, renders natively in GitHub/markdown. **PlantUML**: richer features — coloring, participant grouping, lifeline control |
| Flowcharts | Mermaid or PlantUML | **Mermaid**: cleaner syntax, more node shapes, subgraph support. **PlantUML**: better for UML-strict activity diagrams |
| Timeline | Mermaid or PlantUML | **Mermaid**: simple chronological timelines with sections. **PlantUML**: signal-level timing with state transitions |

If the user has already specified a framework (e.g., "make me a sequence diagram in PlantUML"), skip the question and use what they asked for.

### Context clues that can inform — but not replace — asking

The following signals can help you narrow down which options are worth highlighting, but they don't mean you should skip asking:

- User's project already uses `.puml` files → lean toward suggesting PlantUML
- User mentions "C4 model", "workspace", or wants multiple architectural views from one model → Structurizr is likely the right fit (use the C4 section above)
- User needs fine-grained UML control (stereotypes, notes, skinparams) → worth flagging PlantUML's strengths

These are context clues, not defaults. Even if the context suggests one framework, still ask — the user may have a different preference or constraint you're not aware of.

## Reading the Reference Files

Before writing any diagram code, **read the reference file** for the selected framework. Each reference contains the exact syntax, complete examples, common pitfalls, and documentation links for that framework.

| Framework | Reference File | When to Read |
|---|---|---|
| PlantUML | `references/plantuml.md` | Any PlantUML diagram |
| Mermaid | `references/mermaid.md` | Any Mermaid diagram |
| Structurizr | `references/structurizr.md` | Any Structurizr/C4 diagram |

The references are organized by diagram type with a table of contents, so you can jump to the relevant section rather than reading the entire file.

## Generating the Diagram Code

After reading the reference, follow these principles:

### Only include what the user asked for

Generate exactly the elements, participants, and events the user specified — no more, no less. This is critical because adding things the user didn't ask for wastes their time reviewing and removing unwanted elements.

- **Don't add participants or systems** the user didn't mention (e.g., don't add an "Auth Server" to a sequence diagram if the user only said "OAuth Provider", and don't add an "External Payment Gateway" to a C4 diagram when the user only listed internal services)
- **Don't expand or paraphrase events into sub-events** (e.g., if the user says "Q1 is research and prototyping", the events are "Research" and "Prototyping" — don't replace them with "Requirements gathering", "Prototype development", "Technical validation")
- **Don't add extra detail or sub-components** beyond what was asked for

If you think the diagram would benefit from additional elements, tell the user what you'd suggest adding and why, and let them decide.

### Structurizr: offer additional C4 levels

Structurizr's strength is generating multiple views from one model. When the user picks Structurizr for a specific C4 level (e.g., a container diagram), let them know that you can also generate other levels from the same model — for example: "I've created the container diagram. Since we're using Structurizr, I can also generate a system context view from the same model at no extra effort — would you like that?" Don't generate extra views silently; offer them explicitly.

### Keep it readable
- Use meaningful element names and IDs (not `A`, `B`, `C`)
- Add descriptions where the syntax supports them
- Group related elements (using boundaries, subgraphs, partitions, etc.)
- Add a title to every diagram

### Match the level of detail to the audience
- Executive/overview → fewer elements, bigger picture, labeled relationships
- Developer/technical → more components, technology annotations, protocol details
- If unsure, start high-level and offer to drill down

### Structure for maintainability
- Declare participants/elements before relationships
- Use consistent naming conventions within the diagram
- Add comments in the code explaining non-obvious design decisions

## Verification

After generating the code, verify it against these checks. These catch real bugs that break rendering — don't skip them.

1. **Syntax correctness** — does the code follow the rules in the reference? Check for:
   - Correct opening/closing tags or keywords
   - Properly matched braces, brackets, or control structures
   - Required imports or includes (especially for PlantUML C4)
   - No reserved word conflicts

2. **Activation/deactivation pairs (sequence diagrams)** — every `activate` must have a matching `deactivate`, and you cannot `deactivate` a participant that isn't currently activated. Walk through the diagram step by step: track which participants are active, and confirm that each deactivation corresponds to a prior activation on the same participant. Mismatched pairs cause rendering errors.

3. **Relationships exist (Structurizr and C4 diagrams)** — after defining all elements in the model, you must define the relationships between them as a separate step. A Structurizr model with elements but no `->` relationships will render as disconnected boxes — which is almost never what the user wants. Walk through each container/component and verify it has at least one relationship connecting it to another element. This is the most commonly missed step in Structurizr diagrams.

4. **Semantic correctness** — does the diagram actually represent what the user asked for?
   - All mentioned entities are present (and no unmentioned ones were added)
   - Relationships flow in the correct direction
   - Labels and descriptions are accurate

5. **Common pitfalls** — each reference file has a "Common Pitfalls" section per diagram type. Check the generated code against those specific issues.

## Rendering a Preview

After verification, render the diagram so the user can see it visually:

### Mermaid
Mermaid diagrams can be rendered directly in a `.mermaid` file or within a markdown code block. Save the output as a `.mermaid` file for the user.

### PlantUML
Use the PlantUML online server to render:
```
https://www.plantuml.com/plantuml/png/~1{encoded}
```
Or if a local PlantUML JAR is available, render via command line:
```bash
java -jar plantuml.jar diagram.puml
```
The reference file has the documentation links where the user can also paste the code to preview.

### Structurizr
Structurizr diagrams can be previewed at https://structurizr.com/dsl or using Structurizr Lite locally. Save the output as a `.dsl` file and point the user to the preview tool.

## Output

Save the diagram code to a file with the appropriate extension:
- PlantUML → `.puml`
- Mermaid → `.mermaid`
- Structurizr → `.dsl`

If the user wants the diagram embedded in a markdown document, wrap Mermaid code in a ` ```mermaid ` code block. For PlantUML and Structurizr, save as separate files and reference them.
