# planning

An AI-first planning framework for tracking project ideas, specifications, and research — designed to be used entirely through AI coding agents like [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## What Is This?

A structured repository where AI agents manage all the planning artifacts — specs, research notes, assumption tracking, session state — so you can think at the product level while your agent handles the bookkeeping.

You describe what you want to build. The agent researches, drafts specs, tracks assumptions with confidence scores, runs experiments, and produces implementation plans — all persisted across sessions so you never lose context.

## Getting Started

1. **Clone this repo** and open it in Claude Code (or another AI coding agent)
2. The agent reads `CLAUDE.md` for instructions automatically
3. Use slash commands to drive the workflow:

| Command | Purpose |
|---------|---------|
| `/new-project` | Create a new project |
| `/new-idea` | Add an idea to a project |
| `/continue` | Pick up previous work |
| `/iterate` | Refine a spec with assumption tracking |
| `/research` | Conduct focused research (web + codebase) |
| `/spike` | Run an experiment to validate an assumption |
| `/implement` | Convert a spec into repo-local implementation plans |
| `/export` | Generate a shareable spec document |
| `/milestone` | Complete current work as a milestone and start the next phase |
| `/status` | View project dashboard |
| `/update-repo` | Evolve the repo itself |

## How It Works

### Planning Flow

```
Loose idea → /research → Draft spec → /iterate → Refined spec → /implement → Implementation plan
                                          ↑                          |
                                          └── /spike (validate) ─────┘
```

1. **Research** — The agent explores your codebase and searches the web in parallel using sub-agents
2. **Draft** — Findings are synthesized into a structured spec
3. **Iterate** — Assumptions are extracted, scored for confidence (1-10), and tracked. You address them one by one until confidence is high
4. **Implement** — The spec is converted into file-level implementation plans optimized for coding agents

### Cross-Session Persistence

Every idea has a `session.md` that captures progress, decisions, open questions, and next steps. When you return with `/continue`, the agent loads full context and picks up exactly where you left off.

### Multi-Milestone Support

Large features are broken into milestones. When a phase is complete, `/milestone` archives everything and resets the workspace for the next phase — with full history preserved.

## Repository Structure

```
planning/
├── CLAUDE.md              ← Agent instructions (Claude Code)
├── AGENTS.md              ← Agent instructions (other AI agents)
├── registry.yaml          ← Master index of all projects and ideas
├── bin/planning           ← CLI for scaffolding (saves agent context window)
├── projects/
│   └── <project-slug>/
│       ├── project.yaml   ← Project metadata and repo URLs
│       ├── context.md     ← Living architecture and decision notes
│       └── ideas/
│           └── <NNN>-<slug>/
│               ├── spec.md         ← The specification / PRD
│               ├── research.md     ← Research notes and findings
│               ├── session.md      ← Cross-session conversation state
│               ├── assumptions.md  ← Tracked assumptions with confidence scores
│               └── spikes/         ← Experiment code
├── templates/             ← Scaffolding templates
└── .claude/
    ├── settings.json      ← Hooks (session start, stop, compaction)
    ├── agents/            ← Sub-agent definitions (explorer, researcher, planner)
    └── skills/            ← Slash command definitions
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (or another AI coding agent that reads `AGENTS.md`)
- Python 3 (for `bin/planning` CLI)
- `PyYAML` (`pip install pyyaml`)
- `gh` CLI (optional, for GitHub integration)

## Customization

- **Add your own skills** — Create `.claude/skills/<name>/SKILL.md` with frontmatter and instructions
- **Modify templates** — Edit files in `templates/` to change how new specs, sessions, etc. are scaffolded
- **Add hooks** — Edit `.claude/settings.json` to run shell commands on session events
- **Tune agent instructions** — Edit `CLAUDE.md` to match your workflow preferences

## License

MIT
