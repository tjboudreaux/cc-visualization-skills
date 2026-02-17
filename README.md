# cc-visualization-skills

6 Visualization Skills for Claude Code. Mermaid diagrams, ASCII architecture maps, workflow blueprints, state machines, CLI cheatsheets, and retrospective templates.

## Skills

| Skill | Description |
|-------|-------------|
| `tools-mermaid` | Mermaid diagram syntax for flowcharts, sequence diagrams, ER diagrams, state machines, Gantt charts, and more |
| `tools-visual-ascii-arch` | Layered ASCII architecture diagrams for terminals, PRs, and ADRs |
| `tools-visual-workflows` | Multi-step workflow flowcharts and timelines |
| `tools-visual-state-machines` | User journey and process state machine storyboards |
| `tools-visual-cheatsheets` | Portable ASCII CLI command reference panels |
| `tools-visual-retro` | Retrospective and experiment readout templates |

## Installation

### Claude Code Plugin

```bash
/plugin install tjboudreaux/cc-visualization-skills
```

### Factory Plugin

Add to `.factory/settings.json`:

```json
{
  "enabledPlugins": {
    "visualization-skills@cc-visualization-skills": true
  }
}
```

## Usage

```
> Create a Mermaid sequence diagram for this API flow
> Draw an ASCII architecture diagram of the system
> Build a CLI cheatsheet for our deployment commands
> Create a state machine for the user onboarding flow
```

## License

MIT
