---
title: SEACOW(r) for Claude Code projects
publish: true
---

# SEACOW(r) for Claude Code projects

How to apply the SEACOW(r) framework to a [Claude Code](https://claude.com/claude-code)
project — specifically the structure of the `.claude/` directory and the
surrounding repo.

## Claude Code's organizational primitives

- **Skills** (`.claude/skills/<name>/SKILL.md`) — reusable analytical / procedural capabilities loaded on demand.
- **Agents** (`.claude/agents/<name>.md`) — specialized sub-agents Claude can spawn.
- **Commands** (`.claude/commands/<name>.md`) — slash-commands that wrap prompts.
- **Hooks** (in `.claude/settings.json`) — shell hooks fired on tool events.
- **Settings** (`.claude/settings.json`, `.claude/settings.local.json`) — permissions, env, hooks.
- **CLAUDE.md** at any depth — instructions for Claude when working in that directory.
- **AGENTS.md** at any depth — universal cross-tool agent instructions.
- **Plans** (in `~/.claude/plans/` or per-project) — staged implementation plans.
- **Memory** (in `~/.claude/projects/<id>/memory/`) — persistent per-project memory.

## Mapping SEACOW(r) → Claude Code

| Component | Question on resume | Where the answer lives |
|---|---|---|
| **System** | Which rules and tools govern this? | Entry instructions (`AGENTS.md`, `CLAUDE.md`) and harness settings |
| **Entity** | Who is it for, who may read it, who decides? | The owner, the lead session, workers, other projects and public readers, each with different read rights |
| **Capture** | Where did it enter? | An inbox and a dated daily log |
| **Work** | What is active, and with what evidence? | One file per active task carrying five fields (outcome owed, last verified result, governing decision, dependencies, next step), plus research notes and handoffs |
| **Output** | What is settled, and for whom? | Memory for future sessions, patterns, principles and published derivatives |
| **relation** | What does it depend on, and what must be refreshed? | Index files, dependency pointers, descriptions and supersession links |

Load it in layers, for humans and agents alike:

- **L0, always loaded (one screen at most):** the entry instructions, this map and the names of active task files.
- **L1, on attach:** the active task file's five fields; **L2, on demand:** only the passages its dependency pointers name.
- **L3, evidence:** logs, transcripts and external sources, read to verify and never pasted forward.

## Two-level structure: user-level vs project-level

- **`~/.claude/`** is the user's personal scaffold — skills, agents, commands they bring to every project.
- **`<project>/.claude/`** is the project's scaffold — project-specific skills, agents, hooks, instructions.

Treat them as two separate **Systems** in SEACOW(r) terms — they have
different Entities (user-only vs project-readable) and often different
Capture / Work / Output rules.

## Public-vs-private skill / agent split

If your project is open-source, the `.claude/` folder is *public*. That
creates a tension with the "richer personal user-level skills" pattern —
your `~/.claude/skills/seacow-conventions/SKILL.md` may contain personal
paths and project-specific examples that don't belong in the public scaffold.

The pattern this repo uses:

- Canonical **public** copies of skills / agents live in `02-tools/skills/` and `02-tools/agents/`.
- Thin pointers in `.claude/skills/` and `.claude/agents/` re-declare frontmatter and defer to the canonical body.
- The user's `~/.claude/` versions stay richer with personal context.

## Recommended starter structure

```
project/
├── AGENTS.md                       # universal agent instructions
├── CLAUDE.md                       # Claude-specific (skill preloading)
├── README.md
├── .claude/
│   ├── settings.json               # permissions, hooks (committed)
│   ├── settings.local.json         # per-machine paths (gitignored)
│   ├── skills/
│   │   └── <skill>/SKILL.md        # public scaffold
│   └── agents/
│       └── <agent>.md
└── ...                             # source code, docs, KB
```

For a docs / KB-only project (like this repo), drop the source code; everything
else stays.

## Multi-session persistence

Long-lived projects need somewhere to put the Capture, Work and Output
locations from the map above. Start with whatever the project already has.
One option is a `knowledge-base/` folder with numbered zones that follow the
[temperature gradient](../01-framework/design-principles.md#7-the-temperature-gradient-when-used)
(00-inbox, 01-working, 02-learnings, 03-reference, 04-archive). Temperature
paces content through Capture, Work and Output; it doesn't replace them. A
skill such as `knowledge-curator` can nudge the AI to respect whichever
layout you choose.

This repo deliberately *omits* the gradient for v0.1.0 — see [README.md § Conventions](../README.md#conventions).

## Cross-references

- The KB-as-the-project's-brain principle: [../01-framework/design-principles.md](../01-framework/design-principles.md#appendix-knowledge-base-as-the-projects-brain).
- The user's broader workflow scaffold: [cybersader/agentic-workflow-and-tech-stack](https://github.com/cybersader/agentic-workflow-and-tech-stack) (public).
