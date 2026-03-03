[中文](README_zh.md) | **English**

# Documentation System — Cursor Agent Skill

A [Cursor](https://cursor.com) Agent Skill that enforces a three-tier documentation system across your project. After every code change, the agent automatically checks which docs need updating and follows the correct writing style for each tier.

## The Three Tiers

| Tier | Directory | Purpose | Conflict Priority |
|------|-----------|---------|-------------------|
| **AI Authoritative** | `docs/authoritative/` | Architecture invariants, interface contracts, module boundaries | Highest |
| **AI Operational** | `TODO.md`, `docs/operational/` | Current tasks, directory navigation, execution context | Medium |
| **Human Explanatory** | `DEVLOG.md`, `README.md`, `docs/explanatory/` | Product notes, design decisions, dev logs | Lowest |

Only **AI Authoritative** docs produce binding constraints. The other tiers are contextual or informational.

## What This Skill Does

- Reminds the agent to update the right docs after code changes
- Enforces the correct writing mode per tier (declarative vs narrative vs status-only)
- Keeps `TODO.md` lean (≤80 lines) and archives completed items
- Keeps `DEVLOG.md` fresh (≤150 lines, last 2 weeks) and archives old entries
- Points the agent to `docs/DOCS_INDEX.md` as the single entry point

## Installation

Copy the `SKILL.md` file into your Cursor project:

```bash
mkdir -p .cursor/skills/documentation-system
cp SKILL.md .cursor/skills/documentation-system/
```

Then set up the matching directory structure in your project:

```
docs/
├── DOCS_INDEX.md                  # AI entry point
├── DOCUMENTATION_SYSTEM.md        # Meta-doc (constitution)
├── authoritative/ARCHITECTURE.md  # Architecture, contracts, invariants
├── operational/FILE_STRUCTURE.md  # Annotated directory tree
├── explanatory/
│   ├── PRODUCT.md                 # Product positioning, UX specs
│   ├── DESIGN_NOTES.md            # Design decisions
│   ├── SETUP.md                   # Local development
│   └── DEPLOY.md                  # Deployment
├── plans/                         # Implementation plans, reviews
├── archive/                       # Archived TODOs, old DEVLOGs
└── reference/                     # External references
TODO.md                            # Active tasks
DEVLOG.md                          # Recent dev log
```

## Post-Change Checklist

The agent uses this table after every code change:

| Change Type | Update |
|-------------|--------|
| Architecture / invariant change | `docs/authoritative/ARCHITECTURE.md` |
| New / modified API | `docs/authoritative/ARCHITECTURE.md` (contracts section) |
| New directory / key file | `docs/operational/FILE_STRUCTURE.md` |
| Completed TODO | `TODO.md` → `docs/archive/DONE.md` |
| Design decision | `DEVLOG.md` or `docs/explanatory/DESIGN_NOTES.md` |
| Dev workflow change | `docs/explanatory/SETUP.md` |
| Deploy workflow change | `docs/explanatory/DEPLOY.md` |

## Writing Modes

| Mode | Scope | Allowed | Forbidden |
|------|-------|---------|-----------|
| **Authoritative** | `authoritative/` | Declarative, constraints, structured | Narrative, history, vague language |
| **Operational** | `TODO.md`, `operational/` | Current state, priorities | Completed items, design explanations |
| **Explanatory** | `DEVLOG.md`, `explanatory/`, `README.md` | Narrative, trade-offs, "why" | Binding language ("must" / "must not") |

## License

MIT
