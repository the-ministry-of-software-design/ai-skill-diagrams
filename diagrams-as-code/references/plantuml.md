# PlantUML Reference

## Table of Contents
- [Sequence Diagrams](#sequence-diagrams)
- [Activity Diagrams](#activity-diagrams)
- [C4 Diagrams](#c4-diagrams)
- [Timing Diagrams](#timing-diagrams)
- [General Syntax Notes](#general-syntax-notes)

---

## Sequence Diagrams

**Documentation**: https://plantuml.com/sequence-diagram

### Syntax Structure

Every PlantUML diagram is wrapped in `@startuml` / `@enduml`. Participants are declared at the top to control their display order.

### Complete Example

```plantuml
@startuml
title Order Processing

participant "Customer" as C
participant "Web App" as W
participant "API Server" as API
database "Database" as DB

C -> W: Place order
activate W

W -> API: POST /orders
activate API

API -> DB: INSERT order
activate DB
DB --> API: order_id
deactivate DB

API --> W: 201 Created {order_id}
deactivate API

W --> C: Order confirmation
deactivate W
@enduml
```

### Key Syntax Rules

**Participant types** — control the shape of the lifeline header:
- `participant` — default rectangle
- `actor` — stick figure
- `boundary` — boundary shape
- `control` — control circle
- `entity` — entity shape
- `database` — cylinder
- `collections` — stacked rectangles
- `queue` — queue shape

**Arrow types**:
- `->` solid line, solid arrowhead (synchronous call)
- `-->` dotted line, solid arrowhead (return/response)
- `->>` solid line, thin arrowhead
- `-->>` dotted line, thin arrowhead
- `-x` solid line with X (lost message)
- `-\` and `-/` for upper and lower half arrowheads

**Auto-numbering**: add `autonumber` after `@startuml` to automatically number messages. When you use `autonumber`, do **not** also write numbers in the message labels (e.g., don't write `"1. Login request"` — just write `"Login request"`). Writing numbers in both places results in doubled numbering.

**Activation** (lifeline bars):
- `activate Participant` / `deactivate Participant` on separate lines
- Shorthand on the arrow: `C -> W++: message` activates W; `W --> C--: response` deactivates W
- Every `activate` must have a matching `deactivate` on the same participant. You cannot `deactivate` a participant that isn't currently active. After writing the diagram, walk through it step by step and track which participants are active to verify all pairs match.

**Grouping** (boxes around message sequences):
- `alt` / `else` — conditional
- `opt` — optional
- `loop` — repeated
- `par` — parallel
- `group "label"` — custom named group

**Notes**:
- `note left of Participant: text`
- `note right of Participant: text`
- `note over Participant1, Participant2: text`

**Dividers and spacing**:
- `== Section Title ==` — horizontal divider with label
- `|||` — extra vertical spacing
- `||50||` — specific pixel spacing

### Common Pitfalls

1. **Unmatched activate/deactivate** — every `activate` needs a corresponding `deactivate`, or the lifeline bar extends to the end of the diagram
2. **Participant ordering** — undeclared participants appear in the order they're first mentioned in a message; declare them explicitly to control layout
3. **Nested activations** — stacking multiple `activate` on the same participant creates nested bars; make sure the nesting makes semantic sense
4. **Spaces in names** — use quotes: `participant "My Service" as MS`

---

## Activity Diagrams

**Documentation**: https://plantuml.com/activity-diagram-beta

Use the "beta" (new) syntax — it's the actively maintained version.

### Complete Example

```plantuml
@startuml
title Order Fulfillment Process

start

:Receive order;

if (Payment verified?) then (yes)
  :Process payment;

  fork
    :Pick items from warehouse;
  fork again
    :Generate invoice;
  end fork

  :Pack order;

  if (Domestic shipping?) then (yes)
    :Ship via ground;
  else (no)
    :Ship via international carrier;
  endif

  :Send tracking notification;

else (no)
  :Notify customer of payment failure;
  :Cancel order;
endif

stop
@enduml
```

### Key Syntax Rules

**Activities**: wrapped in `:` and `;`
```
:This is an activity;
```

**Conditionals**:
```
if (condition?) then (yes)
  :action;
elseif (other condition?) then (maybe)
  :other action;
else (no)
  :fallback;
endif
```

**Loops**:
```
while (condition?) is (yes)
  :action;
endwhile (no)
```

```
repeat
  :action;
repeat while (again?) is (yes) not (no)
```

**Parallel execution** (fork/join):
```
fork
  :Task A;
fork again
  :Task B;
fork again
  :Task C;
end fork
```

**Partitions** (swimlanes):
```
partition "Department A" {
  :Task 1;
  :Task 2;
}
partition "Department B" {
  :Task 3;
}
```

**Notes**:
```
:Activity;
note right
  This is a note
  about the activity
end note
```

**Color and styling**:
```
:Highlighted activity;<<important>>
#LightBlue:Colored activity;
```

### Common Pitfalls

1. **Missing semicolons** — activities must end with `;` after the closing `:`
2. **Complex nested control flow** — deeply nested `if` + `while` + `fork` combinations can fail to render; simplify or split into sub-diagrams
3. **Switch limitations** — `switch`/`case` can't easily name return arrows; use `if`/`elseif` chains for complex branching
4. **Legacy vs new syntax** — don't mix the old syntax (`(*) -->`) with the new beta syntax (`start`/`stop`)

---

## C4 Diagrams

**Documentation**: https://github.com/plantuml-stdlib/C4-PlantUML

### Required Includes

You MUST include the appropriate C4 library. Use the standard library form (no internet required):

```plantuml
!include <C4/C4_Context>     ' For system context diagrams
!include <C4/C4_Container>   ' For container diagrams
!include <C4/C4_Component>   ' For component diagrams
!include <C4/C4_Deployment>  ' For deployment diagrams
!include <C4/C4_Dynamic>     ' For dynamic/sequence diagrams
```

### Complete Example — Container Diagram

```plantuml
@startuml
!include <C4/C4_Container>

LAYOUT_TOP_DOWN()

title Container Diagram - Banking System

Person(customer, "Banking Customer", "A customer of the bank")

System_Boundary(banking, "Internet Banking System") {
  Container(webapp, "Web Application", "Java, Spring MVC", "Delivers the static content and the single-page application")
  Container(spa, "Single-Page Application", "JavaScript, Angular", "Provides banking functionality via the browser")
  Container(api, "API Application", "Java, Spring Boot", "Provides banking functionality via a JSON/HTTPS API")
  ContainerDb(db, "Database", "Oracle", "Stores user registration, authentication, and access logs")
}

System_Ext(email, "E-mail System", "Microsoft Exchange")
System_Ext(banking_ext, "Mainframe Banking System", "Stores core banking data")

Rel(customer, webapp, "Visits", "HTTPS")
Rel(customer, spa, "Uses", "HTTPS")
Rel(webapp, spa, "Delivers")
Rel(spa, api, "Makes API calls to", "JSON/HTTPS")
Rel(api, db, "Reads from and writes to", "JDBC")
Rel(api, email, "Sends emails using", "SMTP")
Rel(api, banking_ext, "Makes API calls to", "XML/HTTPS")

@enduml
```

### Key Syntax Rules

**Element macros** — each takes (id, "Label", "Description") at minimum:
- `Person(id, "Name", "Description")` / `Person_Ext()` — external person
- `System(id, "Name", "Description")` / `System_Ext()` — external system
- `SystemDb(id, "Name", "Description")` / `SystemQueue()`
- `Container(id, "Name", "Technology", "Description")` / `Container_Ext()`
- `ContainerDb(id, ...)` / `ContainerQueue()`
- `Component(id, "Name", "Technology", "Description")` / `Component_Ext()`

**Boundaries** — group elements visually:
- `System_Boundary(id, "Label") { ... }`
- `Enterprise_Boundary(id, "Label") { ... }`
- `Boundary(id, "Label", "type") { ... }`

**Relationships**:
- `Rel(from, to, "Label")` — default direction
- `Rel(from, to, "Label", "Technology")` — with technology tag
- `Rel_U()`, `Rel_D()`, `Rel_L()`, `Rel_R()` — force direction (up/down/left/right)

**Layout**:
- `LAYOUT_TOP_DOWN()` / `LAYOUT_LEFT_RIGHT()`
- `LAYOUT_WITH_LEGEND()` — adds a legend box
- `LAYOUT_LANDSCAPE()`

### Common Pitfalls

1. **Missing include** — the diagram won't render without the `!include <C4/...>` line
2. **Wrong include level** — using `Component()` macros requires `!include <C4/C4_Component>`, not `C4_Container`
3. **Missing technology parameter** — `Container` and `Component` macros expect a technology string before the description
4. **ID uniqueness** — every element ID must be unique across the entire diagram
5. **Boundary braces** — `System_Boundary` content must be inside `{ ... }`

---

## Timing Diagrams

**Documentation**: https://plantuml.com/timing-diagram

### Complete Example

```plantuml
@startuml
title Request Processing Timeline

concise "Client" as CLIENT
robust "Server" as SERVER
robust "Database" as DB

@0 CLIENT is Idle
@0 SERVER is Idle
@0 DB is Idle

@1 CLIENT is "Sending Request"
@2 SERVER is Processing
@3 DB is Querying
@5 DB is Idle
@5 SERVER is "Sending Response"
@6 CLIENT is "Processing Response"
@7 CLIENT is Idle
@7 SERVER is Idle

highlight 3 to 5 #LightYellow : Database query

@enduml
```

### Key Syntax Rules

**Participant types**:
- `robust "Name" as ID` — shows distinct state blocks with clear transitions (best for systems with named states)
- `concise "Name" as ID` — simplified representation (best for data/message flow)
- `binary "Name" as ID` — two states only (High/Low)
- `analog "Name" as ID` — continuous signal with interpolation
- `clock "Name" as ID` — repeating clock signal

**State changes**:
- `@time_value ID is StateName` — absolute time
- `@+offset ID is StateName` — relative to previous timestamp
- State names with spaces must be quoted: `is "My State"`

**Annotations**:
- `highlight start to end #Color : label` — highlight a time range
- `note top of ID : text` — add a note (concise/binary only)

**Time axis**:
- Enabled by default; hide with `hide time axis`
- Units default to integer ticks

### Common Pitfalls

1. **Missing initial state** — always set state at `@0` for every participant, or the diagram has undefined initial states
2. **Wrong participant type** — `robust` shows state blocks, `concise` shows a simpler line; choose based on what you're representing
3. **Gap rendering** — large time gaps between state changes render as proportionally large visual gaps; consider using relative timing (`@+`) to keep things readable
4. **Multi-word states** — must be quoted: `is "Waiting for Response"`

---

## General Syntax Notes

### Titles and Captions
```plantuml
title My Diagram Title
caption This appears below the diagram
```

### Skinparams (Global Styling)
```plantuml
skinparam backgroundColor #FEFEFE
skinparam handwritten true
skinparam sequenceMessageAlign center
skinparam defaultFontName "Helvetica"
```

### Comments
```plantuml
' This is a single-line comment
/' This is a
   multi-line comment '/
```

### Includes
```plantuml
!include other_file.puml
!include <stdlib_name>
```

### Preview Tools
- **Online**: https://www.plantuml.com/plantuml/uml
- **VS Code**: "PlantUML" extension by jebbs
- **CLI**: `java -jar plantuml.jar input.puml` (generates PNG by default)
- **SVG output**: `java -jar plantuml.jar -tsvg input.puml`
