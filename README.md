# Diagrams-as-Code Skill

LLMs are not reliable producers of diagrams-as-code, be they Mermaid, PlantUML, Structurizr, or others. This skill provides guidance to LLMs so that they can help you to create the diagrams that you need. As of March 2026 it includes guidance for Mermaid, PlantUML, and Structurizr.

## Supported Diagram Types

The skill supports any diagrams that are supported by the underlying frameworks. It may not contain up-to-date guidelines for all diagram types, especially if they have been added to the frameworks recently. If a diagram type doesn't work well please see the Feedback and Contributions section below.

**Examples of some common supported diagrams:**

| Diagram Type | Mermaid | PlantUML | Structurizr |
|---|:---:|:---:|:---:|
| Sequence diagrams | ✓ | ✓ | |
| Flowchart diagrams | ✓ | | |
| Activity diagrams | | ✓ | |
| Class diagrams | ✓ | ✓ | |
| C4 architecture diagrams | ✓ | ✓ | ✓ |
| Entity relationship diagrams (ERDs) | ✓ | ✓ | |
| State machine diagrams | ✓ | ✓ | |
| Timelines | ✓ | | |
| Deployment diagrams | | ✓ | ✓ |
| Timing / signal state diagrams | | ✓ | |

## Compatibility

This skill is compatible with any LLM tool that supports skills, including:

- [Claude Desktop](https://claude.ai/download) (Cowork mode)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)

If you have any issues using the skill with an LLM please see the Feedback and Contributions section below.

## Installation

### Claude Desktop (Cowork mode)

1. Download or clone this repository
2. Open Claude Desktop and go to **Settings → Skills**
3. As this skill has multiple files you will need to create a zip file of the `diagrams-as-code` folder 
4. Click **Add skill** and select the `diagrams-as-code` zip file you just created
5. The skill will appear in your skill list and is ready to use

### Claude Code

1. Download or clone this repository
2. Copy the `diagrams-as-code` folder into your project's `.claude/skills/` directory (or into `~/.claude/skills/`):
   ```bash
   cp -r diagrams-as-code /your/project/.claude/skills/
   ```
3. The skill will be automatically available in your Claude Code session

## How to Use

You can explicitly ask the LLM to use the skill by including `/diagrams-as-code` in your prompt, or the skill will be automatically triggered based on your prompt.

**Explicit example:**
```
/diagrams-as-code create a flowchart of the process of making a cup of tea
```

**Implicit example:**
```
I want a sequence diagram showing a typical login process for a web application
```

You can start from scratch, or give the LLM existing diagram-as-code or even an image (if supported by the LLM) to work from.

If the skill doesn't trigger when you think it should have please see the Feedback and Contributions section below.

## What it Does

1. When triggered the main part of the skill determines what type of diagram you need and in which framework. If you specify a framework it will use that one, else it will use the information in the skill to work out which framework to use. If more than one framework is possible it will ask you to specify which one you want.
2. The skill will load the extra information for the chosen framework and use that to help the LLM to produce the diagram-as-code.
3. The diagram-as-code will be created and verified, using the guidelines in the skill.
4. The diagram-as-code will be returned to you.

## Feedback and Contributions

If you have feedback or would like to contribute to this skill, please open an issue or pull request on the [GitHub repository](https://github.com/the-ministry-of-software-design/ai-skill-diagrams).

Contributions are welcome in the form of:

- Improvements to the existing reference files for Mermaid, PlantUML, and Structurizr
- Support for additional diagram types within the existing frameworks
- Bug reports where the skill produces invalid or incorrect diagram code
- New framework support (e.g. D2, Graphviz)
- Any other bug reports or suggestions
