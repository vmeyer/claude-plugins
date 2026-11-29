# vmeyer-plugins

Claude Code plugin marketplace by Volker Meyer.

## Installation

```
/plugin marketplace add vmeyer/claude-plugins
```

## Available Plugins

### core-skills

Foundational skills for everyday agent work, starting with a guided workflow for building and testing skills. Requires skill-creator and writing-for-agents (see the plugin README).

**Install:**
```
/plugin install core-skills@vmeyer-plugins
```

**Skills:**
- `/core-skills:building-skills` — Build or rework a skill: interview, baseline without the skill, write, test, prune, measure triggering

[View on GitHub](https://github.com/vmeyer/core-skills)

### diagram-skills

Create beautiful dark-mode diagrams as Excalidraw JSON or HTML/CSS. Visual argument diagrams with hand-drawn aesthetics, automatic PNG rendering, and shared brand palette.

**Install:**
```
/plugin install diagram-skills@vmeyer-plugins
```

**Skills:**
- `/diagram-skills:excalidraw-diagram` — Generate `.excalidraw` JSON files with hand-drawn aesthetics
- `/diagram-skills:html-diagram` — Generate standalone `.html` diagram files with clean CSS layouts

[View on GitHub](https://github.com/vmeyer/diagram-skills)

### roundtable

Round-table of distinct personas (customer, architecture, security, engineering excellence, pragmatism, operations, testing and more), each backed by its own subagent, woven into one conversation. Named rooms for architecture, code review, go-live and decisions; optional per-project memory.

**Install:**
```
/plugin install roundtable@vmeyer-plugins
```

**Skills:**
- `/roundtable:roundtable` — Start a round-table in a named room or with a hand-picked cast

[View on GitHub](https://github.com/vmeyer/roundtable)
