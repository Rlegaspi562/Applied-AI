# AI Applied — WAT Config & Scaffolding Design

**Date:** 2026-04-18
**Owner:** Rumil Legaspi
**Status:** Approved for implementation

## Purpose

Establish the master configuration (`CLAUDE.md`) and folder scaffolding for the **AI Applied** project — the home of Rumil's "Applying Cool AI Things" LinkedIn series. The config defines how Claude Code operates on this project using the **WAT framework** (Workflows – Agent – Tools), and the folder structure supports a hybrid model: shared series-level assets at root, with each build isolated under `/builds/`.

## Context

"AI Applied" is a long-running series. Each post is a focused, non-trivial, AI-powered proof-of-concept aimed at healthcare/clinical-ops/data professionals who aren't necessarily technical. The first build is the **Interactive Gantt Chart Agent**. Subsequent builds (Protocol Deviation Classifier, EDC Form Field Generator, SAP First-Draft Agent, etc.) share a common rhythm:

1. Identify a real pain point
2. Build a focused AI-powered app/agent
3. Record a demo + write LinkedIn post using the series formula

This shared rhythm is why a **hybrid** structure works: common workflows (post formula, demo recording, writeup) and common tools (Claude API wrapper, post formatter) live at the root and are reused; each build's internals are fully isolated.

## The WAT Framework

**W — Workflows:** Step-by-step procedures that orchestrate the work. Markdown files describing *how* to do recurring tasks.

**A — Agent:** Claude Code itself — the AI agent that reads this file, plans, and executes. The framework describes how Claude Code operates on the project. Agents built *inside* individual builds are deliverables, not a framework layer — they live within their build's folder.

**T — Tools:** Scripts and integrations the agent uses to get things done — API wrappers, formatters, recording helpers, etc.

## Folder Structure

```
AI Applied/
├── CLAUDE.md                        # Master config — WAT framework + series playbook
├── .env                             # API keys & secrets (gitignored, never commit)
├── .gitignore                       # Excludes .env, /temp/, node_modules, build artifacts
│
├── workflows/                       # SHARED procedures (reused every build)
│   ├── new-build-kickoff.md         # How to start a new Cool AI Thing
│   ├── linkedin-post-formula.md     # Pain → demo → non-trivial → question
│   ├── demo-recording.md            # Screen-recording / GIF standards
│   └── build-writeup.md             # Writeup template
│
├── tools/                           # SHARED scripts & integrations
│   ├── claude-client.*              # Claude API wrapper
│   ├── post-formatter.*             # LinkedIn post formatter
│   └── (future shared helpers)
│
├── builds/                          # Each Cool AI Thing, fully isolated
│   └── 01-gantt-agent/              # Build #1 — Interactive Gantt Chart Agent
│       ├── CLAUDE.md                # Build-specific context
│       ├── workflows/               # Build-specific procedures
│       ├── tools/                   # Build-specific scripts (incl. internal agents)
│       ├── src/                     # Application code
│       └── README.md
│
└── temp/                            # Scratchpad (gitignored)
    ├── outputs/                     # Generated artifacts: GIFs, screenshots, drafts
    └── resources/                   # Inputs: sample CSVs, raw text, references
```

### Placement Rules

- **Reused across builds → root** (`/workflows/`, `/tools/`).
- **Specific to one build → inside that build** (`/builds/<NN-name>/workflows/`, `/builds/<NN-name>/tools/`).
- **Ephemeral or generated → `/temp/`** (never committed).
- **Secrets → `.env`** (never committed).
- **Build folders are numbered** (`01-`, `02-`, …) to preserve series order.

## CLAUDE.md Contents

The root `CLAUDE.md` will contain:

1. **Series identity** — one-paragraph intro: what "Applying Cool AI Things" is, target audience (clinical ops, healthcare, data, non-technical business professionals), tone (practical and applied).
2. **WAT framework** — the W/A/T definitions above.
3. **Folder structure map** — a compact tree + placement rules.
4. **LinkedIn post formula** — the 4-beat structure (pain → demo → non-trivial → question) and `#ApplyingCoolAIThings` tag reference, with a pointer to `/workflows/linkedin-post-formula.md` for details.
5. **Build kickoff checklist** — pointer to `/workflows/new-build-kickoff.md`.
6. **Conventions** — `.env` for secrets, `/temp/` is gitignored, builds are numbered and self-contained, shared logic belongs at root.

## Addendum — Build Lifecycle Workflow & Custom Subagents

Added 2026-04-18 after meta-brainstorm with Rumil. The scaffolding now includes the operating workflow for the series and the custom subagents that serve it.

### Operating Choices (approved)

- **Cadence:** no fixed cadence; calibrate via Build #1. Aspirational target 3+/week.
- **Driver split (collaborative):** Rumil owns ideation, voice, publish. Agents own spec → plan → build → demo → first-draft post. Three approval checkpoints (after spec, after working demo, before publish).
- **Ideation:** `workflows/backlog.md` holds one-liner ideas. Chosen ideas expand into a brief via an interactive `brief-expansion` workflow. Direct briefs (no backlog step) also supported.
- **Voice capture:** Build #1 uses a generic draft → Rumil rewrites → diff codified into voice rules for Build #2+. The Paperclip project's marketer agent is the authoritative source for voice specs (see memory reference).
- **Tech stack (bounded):** Next.js + TypeScript (interactive UI), Python + Streamlit or FastAPI (data/backend), plain HTML/JS (one-pagers). Pick per build from this list.
- **Ready-to-post gate:** structured reviewer checklist + per-build retro captured at `builds/NN-<name>/retro.md` (updated 48h post-publish with metrics).

### Build Lifecycle (9 phases)

```
0. Ideate (Rumil)             → backlog entry
1. Brief (agent + Rumil)      → builds/NN-<name>/brief.md
2. Spec (agent)               → docs/superpowers/specs/<date>-<name>-design.md
                                ← CHECKPOINT 1: Rumil approves
3. Plan (agent)               → docs/superpowers/plans/<date>-<name>.md
4. Build (agent, subagent-driven) → builds/NN-<name>/src/
5. Demo (agent/tool)          → temp/outputs/NN-<name>-demo.gif → builds/NN-<name>/demo.gif
                                ← CHECKPOINT 2: Rumil approves working demo
6. Draft post (agent)         → builds/NN-<name>/post.md
7. Review (agent)             → reviewer checklist loop; fixes until pass
                                ← CHECKPOINT 3: Rumil reviews package, publishes
8. Retro (Rumil + agent)      → builds/NN-<name>/retro.md (updated 48h after publish)
```

### Additional Shared Workflow Docs

On top of the four original (`new-build-kickoff.md`, `linkedin-post-formula.md`, `demo-recording.md`, `build-writeup.md`), add:

- `workflows/backlog.md` — running list of one-liner build ideas.
- `workflows/brief-expansion.md` — interactive interview procedure: one-liner → full brief with pain, audience, non-trivial hypothesis, allowed-stack pick.
- `workflows/ready-to-post-checklist.md` — the reviewer gate:
  - Pain point stated in one line
  - Demo is <30s, 1280×720+, shows input → output
  - "Why non-trivial" has 2-4 concrete bullets (not hand-wavy)
  - Post follows the 4-beat formula
  - Voice-check: no generic AI-slop phrases (e.g., "leverage", "unlock", "in today's world")
  - Hashtag `#ApplyingCoolAIThings` + closing question present
  - No placeholders / TODOs / broken links
- `workflows/retro-template.md` — per-build retro format: time spent per phase, what took longest, what I'd change, post metrics at 48h.
- `workflows/build-lifecycle.md` — canonical reference for the 9-phase flow above.

### Custom Subagents (`.claude/agents/`)

Three autonomous subagents, stored as markdown in `.claude/agents/`. Roles requiring human dialogue stay as workflows, not subagents.

1. **`post-copywriter.md`** — inputs: build brief, spec summary, demo description. Output: LinkedIn post draft using the 4-beat formula. Instructed to consult the Paperclip marketer agent for voice when accessible; until then, produces a baseline draft Rumil will rewrite.

2. **`post-reviewer.md`** — inputs: the full post package (demo path, draft post, build metadata). Runs `workflows/ready-to-post-checklist.md` and returns pass/fail with a specific fix list. Does NOT rewrite.

3. **`demo-checker.md`** — inputs: path to demo GIF/MP4. Checks duration (<30s), resolution (≥1280×720), presence of input and output frames. Returns pass/fail and what's wrong.

### Folder Structure (updated)

```
AI Applied/
├── CLAUDE.md
├── .env
├── .env.example
├── .gitignore
├── .claude/
│   └── agents/
│       ├── post-copywriter.md
│       ├── post-reviewer.md
│       └── demo-checker.md
│
├── workflows/
│   ├── new-build-kickoff.md
│   ├── linkedin-post-formula.md
│   ├── demo-recording.md
│   ├── build-writeup.md
│   ├── build-lifecycle.md            ← new
│   ├── backlog.md                    ← new
│   ├── brief-expansion.md            ← new
│   ├── ready-to-post-checklist.md    ← new
│   └── retro-template.md             ← new
│
├── tools/
├── builds/
└── temp/
    ├── outputs/
    └── resources/
```

### CLAUDE.md Additions

CLAUDE.md now also:
- References the 9-phase lifecycle and the three checkpoints
- Lists the allowed tech stacks and when to pick which
- Points to `.claude/agents/` for custom subagents
- Lists all shared workflow docs with one-line descriptions

## Non-Goals

- **Not designing Build #1 (Gantt Agent) in this spec.** That's a separate brainstorm after scaffolding lands.
- **No framework for agents-inside-builds.** Each build decides its own internal structure beyond the required `CLAUDE.md`, `workflows/`, `tools/`, `src/`, `README.md`.
- **No CI, tests, or deploy pipelines.** Out of scope for initial scaffolding.
- **Not building a full voice style guide yet.** Voice rules are extracted from Build #1's rewrite diff; the copywriter agent ships with placeholder instructions until then.
- **No ruflo integration.** Evaluated and deferred — may revisit in a future build.

## Implementation Scope

1. Create `CLAUDE.md` at project root with the six sections above.
2. Create folders: `/workflows/`, `/tools/`, `/builds/`, `/temp/`, `/temp/outputs/`, `/temp/resources/`.
3. Create `.env` (empty placeholder) and `.env.example` (showing required keys: `ANTHROPIC_API_KEY`).
4. Create `.gitignore` excluding `.env`, `/temp/`, `node_modules`, common build artifacts.
5. Create placeholder workflow stubs: `new-build-kickoff.md`, `linkedin-post-formula.md`, `demo-recording.md`, `build-writeup.md` — each a one-paragraph stub, fleshed out later.
6. Leave `/tools/` and `/builds/` empty (populated when Build #1 starts).

## Success Criteria

- Running `ls` at root shows `CLAUDE.md`, `.env`, `.env.example`, `.gitignore`, `workflows/`, `tools/`, `builds/`, `temp/`.
- `CLAUDE.md` explains WAT in under 400 words and makes clear where new work should go.
- A fresh Claude Code session reading `CLAUDE.md` can answer: "Where do I put a new shared workflow?" and "Where does Build #2 go?" correctly.
- `.env` is gitignored; `.env.example` shows required keys without values.
