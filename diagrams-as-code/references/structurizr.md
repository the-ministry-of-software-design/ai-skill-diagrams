# Structurizr DSL Reference

## Table of Contents
- [Overview](#overview)
- [Core Structure](#core-structure)
- [Defining Elements](#defining-elements)
- [Defining Relationships](#defining-relationships)
- [Defining Views](#defining-views)
- [Themes and Styles](#themes-and-styles)
- [Dynamic Views (Sequence Diagrams)](#dynamic-views)
- [Common Pitfalls](#common-pitfalls)

---

## Overview

**Documentation**: https://docs.structurizr.com/dsl
**Language Reference**: https://docs.structurizr.com/dsl/language
**Cookbook**: https://docs.structurizr.com/dsl/cookbook/

Structurizr DSL is purpose-built for the C4 model. Unlike PlantUML and Mermaid where you draw shapes and arrows, Structurizr lets you define a software architecture **model** and then create multiple **views** of that model. This means you define your system once and can generate system context, container, component, and deployment diagrams from the same source.

This is a significant advantage for architecture documentation: changing a relationship in the model automatically updates every view that includes those elements.

---

## Core Structure

Every Structurizr file follows this skeleton:

```
workspace "Name" "Description" {

    model {
        // People, systems, containers, components go here
        // Relationships also go HERE — inside model { }, not outside it
    }

    views {
        // Which views to render from the model
    }

}
```

The `model` block defines *what exists*, including both elements **and relationships**. The `views` block defines *what to show*. A common mistake is placing relationships outside the `model` block (e.g., after the `views` closing brace) — Structurizr will not parse these and the diagram will have no arrows.

---

## Defining Elements

### People

```
person "Name" "Description" "Tags"
```

```
customer = person "Customer" "A user of the banking system"
admin = person "System Admin" "Manages the platform" "Staff"
```

### Software Systems

```
softwareSystem "Name" "Description" "Tags" {
    // Containers go here
}
```

```
bankingSystem = softwareSystem "Internet Banking" "Allows customers to view accounts" {
    webapp = container "Web Application" "Delivers static content" "Java, Spring MVC"
    api = container "API" "Provides banking functionality" "Java, Spring Boot"
}

emailSystem = softwareSystem "E-mail System" "Sends notifications" "External"
```

The `"External"` tag is used by convention for systems outside your control — it changes the visual styling when using the default theme.

### Containers (inside a Software System)

```
container "Name" "Description" "Technology" "Tags"
```

There is no `containerDb` keyword in Structurizr DSL (that's a PlantUML C4 macro). To render a container as a database cylinder, use a tag and apply the `cylinder` shape in styles:

```
database = container "Database" "Stores data" "PostgreSQL" "Database"
```

Then in the views block:
```
styles {
    element "Database" {
        shape cylinder
    }
}
```

This approach applies to any shape variant — always use `container` and control the visual with tags + styles.

### Components (inside a Container)

```
component "Name" "Description" "Technology" "Tags"
```

### Groups (logical grouping without C4 semantics)

```
group "Group Name" {
    serviceA = container "Service A" "..." "..."
    serviceB = container "Service B" "..." "..."
}
```

### Deployment Nodes

```
deploymentEnvironment "Production" {
    deploymentNode "AWS" {
        deploymentNode "EC2 Instance" {
            containerInstance api
        }
    }
    deploymentNode "Amazon RDS" {
        containerInstance database
    }
}
```

---

## Defining Relationships — Required Step

Relationships are defined separately from elements, and they are essential. A Structurizr model with elements but no relationships will render as disconnected boxes with no arrows — which is almost never what the user wants. After defining all your elements (people, systems, containers, components), you must add relationships to connect them.

Think of it as two passes: first you declare what exists, then you declare how things talk to each other.

### Basic Syntax

```
source -> destination "Description" "Technology" "Tags"
```

### Examples — Relationships INSIDE the model block

Relationships must be inside `model { }`. This is the correct structure:

```
workspace "My System" "" {
    model {
        customer = person "Customer" "..."
        system = softwareSystem "My System" "..." {
            webapp = container "Web App" "..." "React"
            api = container "API" "..." "Java"
            database = container "Database" "..." "PostgreSQL" "Database"
        }

        // Relationships go here — still inside model { }
        customer -> webapp "Uses" "HTTPS"
        webapp -> api "Makes API calls" "JSON/HTTPS"
        api -> database "Reads from and writes to" "JDBC"
    }

    views {
        container system "Containers" "" {
            include *
            autolayout lr
        }
        styles {
            element "Database" { shape cylinder }
        }
    }
}
```

**Wrong** — relationships outside model:
```
workspace "..." "..." {
    model { ... }
    views { ... }

    // DON'T put relationships here — they won't be parsed
    customer -> webapp "Uses"
}
```

### Verification Checkpoint

After writing all relationships, walk through every container and component in your model and verify:
- Does it have at least one incoming or outgoing relationship?
- If an element has no relationships, either it shouldn't be in the diagram, or you forgot to connect it.

### Important Rules

1. **Define elements before relationships** — you can't reference an element that hasn't been declared yet. Write all elements first, then all relationships.
2. **Unique descriptions** — multiple relationships between the same two elements must have different descriptions
3. **Direction is semantic, not visual** — `A -> B` means "A uses/depends on B"; visual layout is controlled in views

### Hierarchical Identifiers

Add `!identifiers hierarchical` at the workspace level to use dot notation:

```
workspace {
    !identifiers hierarchical

    model {
        system = softwareSystem "My System" {
            api = container "API" "..." "..."
        }
        // Reference as system.api in relationships
    }
}
```

This is helpful in large models where container names might collide across systems.

---

## Defining Views

Views are defined in the `views { }` block. Each view type shows a different level of the C4 model.

### System Context View

Shows the system in scope, its users, and other systems it interacts with.

```
systemContext bankingSystem "SystemContext" "System Context diagram" {
    include *
    autolayout lr
}
```

### Container View

Shows the containers inside a software system.

```
container bankingSystem "Containers" "Container diagram" {
    include *
    autolayout lr
}
```

### Component View

Shows the components inside a container.

```
component api "Components" "Component diagram" {
    include *
    autolayout lr
}
```

### Deployment View

Shows how containers map to infrastructure.

```
deployment bankingSystem "Production" "Deployment" {
    include *
    autolayout lr
}
```

Use `*` instead of a specific system to show all systems in the deployment environment.

### View Parameters

**`include` / `exclude`** — control which elements appear:
```
include *                    // everything connected
include element1 element2    // specific elements
exclude element3             // remove specific elements
```

**`autolayout`** — automatic positioning:
- `autolayout lr` — left to right
- `autolayout tb` — top to bottom
- `autolayout` — default (top to bottom)

**View keys** — the second parameter (e.g., `"SystemContext"`) is a stable key. Keep it consistent across edits to preserve manually-adjusted layouts.

---

## Themes and Styles

### Using the Default Theme

```
views {
    theme default
}
```

The default theme provides standard C4 colors: blue for internal elements, gray for external, dark blue for people.

### Custom Styles

```
views {
    styles {
        element "Person" {
            background #08427b
            color #ffffff
            shape person
        }
        element "Software System" {
            background #1168bd
            color #ffffff
        }
        element "Container" {
            background #438dd5
            color #ffffff
        }
        element "External" {
            background #999999
            color #ffffff
        }
        relationship "Relationship" {
            thickness 2
            color #707070
        }
    }
}
```

### Available Shapes
`box` (default), `roundedbox`, `circle`, `ellipse`, `hexagon`, `cylinder`, `pipe`, `person`, `robot`, `folder`, `webbrowser`, `mobiledeviceportrait`, `mobiledevicelandscape`, `component`

### Applying Styles via Tags

Elements can have custom tags, and styles can target those tags:

```
model {
    api = container "API" "REST API" "Java" "Backend"
}

views {
    styles {
        element "Backend" {
            background #438dd5
        }
    }
}
```

---

## Dynamic Views

**Documentation**: https://docs.structurizr.com/dsl/cookbook/dynamic-view-parallel/

Dynamic views show runtime interactions — similar to sequence diagrams but using your existing model elements. The interactions are automatically numbered.

### Example

```
dynamic bankingSystem "SignIn" "Sign-in flow" {
    customer -> webapp "Enters credentials"
    webapp -> api "POST /auth/login"
    api -> database "SELECT user WHERE..."
    database -> api "User record"
    api -> webapp "JWT token"
    webapp -> customer "Redirect to dashboard"
}
```

### Parallel Interactions

```
dynamic bankingSystem "Dashboard" "Dashboard load" {
    customer -> webapp "Opens dashboard"
    {
        webapp -> api "GET /accounts"
        webapp -> api "GET /transactions"
    }
    api -> webapp "Combined response"
    webapp -> customer "Rendered dashboard"
}
```

The `{ }` block indicates parallel interactions (they receive the same sequence number).

### Important Notes

- Dynamic views use the same elements from your model — you don't redefine them
- Each interaction must be between elements that have a relationship defined in the model
- Numbering is automatic; you can't manually set sequence numbers
- Dynamic views can be scoped to a software system or a container

---

## Common Pitfalls

1. **Forward references** — you cannot reference an element before defining it. Define all elements first, then relationships.
   ```
   // WRONG
   customer -> webapp "Uses"
   customer = person "Customer"

   // CORRECT
   customer = person "Customer"
   customer -> webapp "Uses"
   ```

2. **Tabs vs spaces** — use spaces for indentation. Tabs can cause parsing errors in some versions.

3. **Opening brace placement** — the `{` must be on the same line as the keyword:
   ```
   // WRONG
   model
   {

   // CORRECT
   model {
   ```

4. **Closing brace** — must be on its own line.

5. **Duplicate relationship descriptions** — if `A -> B` appears twice, each must have a unique description string.

6. **View key stability** — changing a view's key string loses any manual layout adjustments. Keep keys consistent.

7. **Missing views block** — a model without views produces no diagrams. Always include at least one view.

8. **No `containerDb` keyword** — unlike PlantUML C4, Structurizr DSL does not have `containerDb`. Use `container` with a `"Database"` tag, then style that tag with `shape cylinder` in the views block.

---

## Preview and Rendering Tools

- **Online**: https://structurizr.com/dsl — paste DSL code and preview
- **Structurizr Lite**: free local tool, run via Docker: `docker pull structurizr/lite` then `docker run -it --rm -p 8080:8080 -v ./:/usr/local/structurizr structurizr/lite`
- **Structurizr CLI**: `structurizr-cli export -workspace workspace.dsl -format plantuml` (can export to PlantUML, Mermaid, DOT, etc.)
- **VS Code**: "Structurizr" extension for syntax highlighting

### File Extension

Save as `.dsl`
