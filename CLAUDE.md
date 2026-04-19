# AI Applied — Project Configuration

This file is loaded by Claude Code at the start of every session in this project. It defines the operating model for all work under **AI Applied**, the home of Rumil Legaspi's "Applying Cool AI Things" LinkedIn series.

---

## The Series

**"Applying Cool AI Things"** — a near-daily LinkedIn series. Each post is a focused, non-trivial, AI-powered proof-of-concept that solves a real pain point.

- **Audience:** clinical ops, healthcare, data, and general business professionals — not necessarily technical.
- **Tone:** practical and applied. No jargon unless the audience already uses it.
- **Bar:** real problem, non-trivial to replicate in a single prompt, but not over-engineered.

Tag every post with `#ApplyingCoolAIThings`.

---

## The WAT Framework

All work is organized around three roles:

- **W — Workflows.** Step-by-step procedures that orchestrate the work. Markdown files describing *how* to do recurring tasks (kickoff, record demo, write post).
- **A — Agent.** Claude Code itself — the AI agent that reads this file, plans, and executes. WAT describes how Claude Code operates on the project. Agents built *inside* specific builds (e.g., a timeline-parser agent inside the Gantt build) are deliverables, not a framework layer — they live inside their build's folder.
- **T — Tools.** Scripts and integrations Claude Code uses to get things done — API wrappers, formatters, recording helpers.

---

## Folder Structure

```
AI Applied/
├── CLAUDE.md                        # This file
├── .env                             # Secrets (gitignored)
├── .env.example                     # Template listing required keys
├── .gitignore
├── .claude/
│   └── agents/                      # Custom Claude Code subagents
│       ├── post-copywriter.md
│       ├── post-reviewer.md
│       └── demo-checker.md
│
├── workflows/                       # SHARED procedures (reused every build)
│   ├── new-build-kickoff.md
│   ├── build-lifecycle.md           # The 9-phase flow
│   ├── backlog.md                   # One-liner build ideas
│   ├── brief-expansion.md           # Interview procedure
│   ├── linkedin-post-formula.md     # 4-beat post structure
│   ├── demo-recording.md            # GIF/MP4 standards
│   ├── ready-to-post-checklist.md   # Reviewer gate
│   ├── build-writeup.md             # README template
│   └── retro-template.md            # Per-build retro format
│
├── tools/                           # SHARED scripts & integrations
│
├── builds/                          # Each Cool AI Thing, fully isolated
│   └── NN-<build-name>/
│       ├── brief.md                 # Expanded from backlog one-liner
│       ├── CLAUDE.md                # Build-specific context
│       ├── workflows/               # Build-specific procedures
│       ├── tools/                   # Build-specific scripts (incl. internal agents)
│       ├── src/                     # Application code
│       ├── demo.gif                 # Final demo
│       ├── post.md                  # LinkedIn post draft
│       ├── retro.md                 # Post-publish retro (updated 48h later)
│       └── README.md
│
└── temp/                            # Scratchpad (gitignored)
    ├── outputs/                     # Generated: GIFs, screenshots, drafts
    └── resources/                   # Inputs: sample CSVs, raw text, refs
```

---

## Build Lifecycle (9 Phases, 3 Checkpoints)

See `workflows/build-lifecycle.md` for full detail.

```
0. Ideate       (Rumil)        → workflows/backlog.md entry
1. Brief        (Agent+Rumil)  → builds/NN/brief.md
2. Spec         (Agent)        → docs/superpowers/specs/…     ← CHECKPOINT 1
3. Plan         (Agent)        → docs/superpowers/plans/…
4. Build        (Agent)        → builds/NN/src/
5. Demo         (Agent/Tool)   → builds/NN/demo.gif           ← CHECKPOINT 2
6. Draft post   (Agent)        → builds/NN/post.md
7. Review       (Agent)        → reviewer loop                 ← CHECKPOINT 3 (publish)
8. Retro        (Rumil+Agent)  → builds/NN/retro.md (48h after)
```

**Driver split:** Rumil owns ideation, voice, publish. Agents own spec → plan → build → demo → first-draft post.

---

## Allowed Tech Stacks

Pick per build in Phase 1 (brief). Defaults:

- **Next.js + TypeScript** — interactive UI builds (Gantt, dashboards).
- **Python + Streamlit or FastAPI** — data-heavy, backend-heavy, or classifier builds.
- **Plain HTML + JS** — true one-pagers with no server.

Deviating from the list requires a note in the brief explaining why.

---

## Custom Subagents (`.claude/agents/`)

- **`post-copywriter`** — drafts LinkedIn post copy using the 4-beat formula.
- **`post-reviewer`** — runs the ready-to-post checklist; returns PASS/FAIL with fixes.
- **`demo-checker`** — verifies demo file meets standards (duration, resolution, format).

Dispatch via Claude Code's `Agent` tool with `subagent_type=<name>`.

---

## LinkedIn Post Formula (summary)

Full detail in `workflows/linkedin-post-formula.md`. 4-beat structure:

1. Open with the pain — one line.
2. Show it working — GIF, under 30s.
3. Why it's non-trivial — 2–4 concrete bullets.
4. Closing question — drives engagement.

Tag: `#ApplyingCoolAIThings`.

---

## Placement Rules

- **Reused across builds → root** (`workflows/`, `tools/`, `.claude/agents/`).
- **Specific to one build → inside that build** (`builds/NN-<name>/workflows/`, `.../tools/`).
- **Ephemeral or generated → `temp/`** (never committed).
- **Secrets → `.env`** (never committed). Required keys documented in `.env.example`.
- **Build folders are numbered** (`01-`, `02-`, …) to preserve series order.

When in doubt: start inside a build. Promote to root only when a second build needs the same thing.

---

## Conventions

- Never commit `.env` or `temp/`. Both are gitignored.
- Builds are self-contained — understandable from their own `CLAUDE.md` + `README.md`.
- Shared logic is promoted, not duplicated.
- Each build gets a retro; skipping it is only allowed with a one-line explanation in the build's README.
