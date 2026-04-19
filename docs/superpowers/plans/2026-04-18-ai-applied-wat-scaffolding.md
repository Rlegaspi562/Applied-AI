# AI Applied — WAT Scaffolding Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold the "AI Applied" project root with the WAT framework `CLAUDE.md`, the 9-phase build lifecycle workflow docs, and three custom Claude Code subagents — so every future "Applying Cool AI Things" build slots into a consistent, low-overhead pipeline.

**Architecture:** Hybrid folder layout — shared `/workflows/`, `/tools/`, and `/.claude/agents/` at root for series-reusable assets; each build isolated under `/builds/<NN-name>/`. `/temp/` is a gitignored scratchpad. `.env` holds secrets; `.env.example` documents required keys. `CLAUDE.md` at root explains WAT, the 9-phase lifecycle, the allowed tech stacks, and where everything lives.

**Tech Stack:** None yet (scaffolding only) — plain markdown and config files. Per-build stacks chosen from the allowed list (Next.js+TS / Python+Streamlit or FastAPI / plain HTML+JS) inside each build's own plan.

---

## File Structure

All paths relative to project root: `C:\Users\Rumil\Documents\Hustle\openclaw services\Claude Code Directory\AI Applied\`

**Files to create:**
- `CLAUDE.md`
- `.env`, `.env.example`, `.gitignore`
- `workflows/new-build-kickoff.md`
- `workflows/linkedin-post-formula.md`
- `workflows/demo-recording.md`
- `workflows/build-writeup.md`
- `workflows/build-lifecycle.md` (the 9-phase canonical flow)
- `workflows/backlog.md` (running idea list)
- `workflows/brief-expansion.md` (interactive interview procedure)
- `workflows/ready-to-post-checklist.md` (reviewer gate)
- `workflows/retro-template.md` (per-build retro format)
- `.claude/agents/post-copywriter.md`
- `.claude/agents/post-reviewer.md`
- `.claude/agents/demo-checker.md`

**Folders to create (empty placeholders):**
- `tools/` — shared scripts
- `builds/` — per-build subprojects
- `temp/outputs/` — generated artifacts
- `temp/resources/` — input scratch files

---

## Task 1: Create `.gitignore`

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: Write `.gitignore`**

```
# Secrets
.env
.env.local
.env.*.local

# Scratchpad — never committed
temp/

# Dependencies
node_modules/
__pycache__/
*.pyc
.venv/
venv/

# Build output
dist/
build/
.next/
out/

# OS / editor
.DS_Store
Thumbs.db
.vscode/
.idea/
*.swp
```

- [ ] **Step 2: Verify file exists**

Run: `ls -la .gitignore`
Expected: file listed, non-zero size.

- [ ] **Step 3: Commit**

```bash
git init  # if not already a repo — skip if "Reinitialized existing Git repository"
git add .gitignore
git commit -m "chore: add .gitignore"
```

---

## Task 2: Create `.env.example` and empty `.env`

**Files:**
- Create: `.env.example`
- Create: `.env`

- [ ] **Step 1: Write `.env.example`**

```
# Claude / Anthropic API — used by all builds
ANTHROPIC_API_KEY=

# Add build-specific keys below as they come up.
# Example (future):
# OPENAI_API_KEY=
```

- [ ] **Step 2: Write empty `.env`**

```
# Real values live here. Never commit. Copy .env.example and fill in.
ANTHROPIC_API_KEY=
```

- [ ] **Step 3: Confirm `.env` is ignored**

Run: `git check-ignore .env`
Expected: `.env`

- [ ] **Step 4: Commit only `.env.example`**

```bash
git add .env.example
git commit -m "chore: add .env.example template"
```

---

## Task 3: Create the four original shared workflow stubs

**Files:**
- Create: `workflows/new-build-kickoff.md`
- Create: `workflows/linkedin-post-formula.md`
- Create: `workflows/demo-recording.md`
- Create: `workflows/build-writeup.md`

- [ ] **Step 1: Write `workflows/new-build-kickoff.md`**

```markdown
# New Build Kickoff

Procedure for starting a new "Applying Cool AI Things" build.

## Steps

1. **Pick the pain point.** One sentence — a real problem a clinical ops, healthcare, data, or business professional actually hits.
2. **Confirm non-trivial.** The build must be something a non-technical user can't replicate in a single prompt, but not an over-engineered product.
3. **Number the build.** Next in sequence: `builds/NN-<short-name>/`.
4. **Scaffold the build folder:**
   - `builds/NN-<name>/brief.md`
   - `builds/NN-<name>/CLAUDE.md`
   - `builds/NN-<name>/workflows/`
   - `builds/NN-<name>/tools/`
   - `builds/NN-<name>/src/`
   - `builds/NN-<name>/README.md`
5. **Follow the 9-phase lifecycle** in `workflows/build-lifecycle.md`.
6. **Record demo & write post** using `workflows/demo-recording.md` and `workflows/linkedin-post-formula.md`.
```

- [ ] **Step 2: Write `workflows/linkedin-post-formula.md`**

```markdown
# LinkedIn Post Formula — Applying Cool AI Things

Every post follows this 4-beat structure.

## 1. Open with the pain
One line. Relatable. Names the real problem the build solves.
Example: "Nobody opens Microsoft Project."

## 2. Show it working
Screen recording or GIF. Input → output. Under 30 seconds.

## 3. Explain what made it non-trivial
2–4 bullet points. What's hard about this that a single prompt can't solve?

## 4. End with a question to drive engagement
Open-ended, related to the pain. Invites the audience to share their version.

## Tag
`#ApplyingCoolAIThings`

## Audience
Clinical ops, healthcare, data, and general business professionals — not necessarily technical.
Tone: practical and applied. No jargon unless the audience already uses it.
```

- [ ] **Step 3: Write `workflows/demo-recording.md`**

```markdown
# Demo Recording Standards

## Requirements
- **Length:** under 30 seconds.
- **Format:** MP4 or GIF. GIF preferred for LinkedIn autoplay.
- **Resolution:** 1280×720 minimum.
- **Content:** show input → output. No voiceover.
- **Cursor:** visible; use highlight/click effects if the tool supports it.

## Storage
- Working file: `temp/outputs/<build-name>-demo.<ext>`
- Final posted version: `builds/NN-<name>/demo.gif`

## Tools (pick one)
- macOS: QuickTime + Gifski
- Windows: ShareX or ScreenToGif
- Cross-platform: OBS + ffmpeg conversion
```

- [ ] **Step 4: Write `workflows/build-writeup.md`**

````markdown
# Build Writeup Template

Each build gets a short writeup at `builds/NN-<name>/README.md`.

## Template

```
# <Build Name>

**Pain:** <one line>

**What it does:** <2–3 sentences>

**Why it's non-trivial:**
- <point 1>
- <point 2>
- <point 3>

**Stack:** <languages, key libraries, API>

**Demo:** <link or path to GIF>

**LinkedIn post:** <URL after posting>
```
````

- [ ] **Step 5: Verify**

Run: `ls workflows/`
Expected: `build-writeup.md  demo-recording.md  linkedin-post-formula.md  new-build-kickoff.md`

- [ ] **Step 6: Commit**

```bash
git add workflows/
git commit -m "docs: add original four shared workflow stubs"
```

---

## Task 4: Create the five new workflow docs (lifecycle, backlog, brief, gate, retro)

**Files:**
- Create: `workflows/build-lifecycle.md`
- Create: `workflows/backlog.md`
- Create: `workflows/brief-expansion.md`
- Create: `workflows/ready-to-post-checklist.md`
- Create: `workflows/retro-template.md`

- [ ] **Step 1: Write `workflows/build-lifecycle.md`**

```markdown
# Build Lifecycle — 9 Phases, 3 Checkpoints

The canonical flow every "Applying Cool AI Things" build follows.

## Phases

| # | Phase        | Driver           | Output                                                    |
|---|--------------|------------------|-----------------------------------------------------------|
| 0 | Ideate       | Rumil            | Entry in `workflows/backlog.md`                           |
| 1 | Brief        | Agent + Rumil    | `builds/NN-<name>/brief.md` (via `brief-expansion.md`)    |
| 2 | Spec         | Agent            | `docs/superpowers/specs/<date>-<name>-design.md`          |
| 3 | Plan         | Agent            | `docs/superpowers/plans/<date>-<name>.md`                 |
| 4 | Build        | Agent            | `builds/NN-<name>/src/`                                   |
| 5 | Demo         | Agent / Tool     | `builds/NN-<name>/demo.gif`                               |
| 6 | Draft post   | Agent            | `builds/NN-<name>/post.md`                                |
| 7 | Review       | Agent            | Reviewer checklist loop; fixes until pass                 |
| 8 | Retro        | Rumil + Agent    | `builds/NN-<name>/retro.md` (48h after publish)           |

## Checkpoints (Rumil approves)

- **After Phase 2 (Spec)** — green-light the design before planning.
- **After Phase 5 (Demo)** — green-light the working demo before post draft.
- **After Phase 7 (Review)** — final review of the package, then publish.

## Allowed Tech Stacks (pick per build in Phase 1 brief)

- **Next.js + TypeScript** — interactive UI builds (Gantt chart, dashboards).
- **Python + Streamlit or FastAPI** — data-heavy, backend-heavy, or classifier builds.
- **Plain HTML + JS** — true one-pagers with no server.

Deviation requires a note in the brief explaining why the allowed list doesn't fit.
```

- [ ] **Step 2: Write `workflows/backlog.md`**

```markdown
# Build Idea Backlog

One-liner build ideas. Capture cheaply; expand into briefs via `brief-expansion.md` when ready to start a build.

## Format

```
- [ ] <pain one-liner> — <audience> — <non-trivial hypothesis>
```

## Active Ideas

<!-- Add one-liners below. Keep the best-ranked ones at the top. -->

- [ ] Clinical Trial Protocol Deviation Classifier — clinical ops — classifies deviations, flags ICH-GCP clause, drafts CAPA summary
- [ ] EDC Form Field Generator — clinical data managers — plain English → structured REDCap/Medidata field spec
- [ ] Statistical Analysis Plan (SAP) First-Draft Agent — biostatisticians — study design in → SAP skeleton out
- [ ] Free-Text Adverse Event Narrative Summarizer — safety/pharmacovigilance — raw source fields → MedDRA-aligned narrative
- [ ] Study Timeline Risk Flagger — clinical ops/PMs — milestones in → scheduling risks out
- [ ] "Explain This Stats Output" Agent — non-stats professionals — SAS/R output → plain-English interpretation
- [ ] Regulatory Submission Checklist Agent — regulatory affairs — CSR section → ICH E3 compliance check

## Shipped

<!-- Move entries here when the build is published, with a link to the LinkedIn post. -->
```

- [ ] **Step 3: Write `workflows/brief-expansion.md`**

```markdown
# Brief Expansion — From One-Liner to Build Brief

Interactive procedure: take a backlog one-liner (or a direct idea) and expand it into a full brief ready for Phase 2 (Spec).

## Input
- A one-liner from `workflows/backlog.md`, OR
- A fresh idea Rumil drops directly.

## Output
- `builds/NN-<name>/brief.md` with the sections below.

## Procedure

Ask Rumil these questions one at a time. Write answers into the brief as you go.

1. **Pain (one line).** Who feels this, where, how often?
2. **Non-trivial hypothesis.** Why can't a non-technical user solve this with one prompt? List 2–4 concrete reasons.
3. **Minimum viable demo.** What's the smallest thing that, when shown as a GIF, makes the pain point feel solved?
4. **Input / output shape.** What does the user paste/upload? What do they get back?
5. **Allowed-stack pick.** Next.js+TS / Python+Streamlit-FastAPI / plain HTML+JS — which, and why?
6. **Out-of-scope explicit list.** What are we deliberately NOT building?

## Brief Template

```markdown
# Build NN: <name>

**Pain:** <one line>
**Audience:** <who>

**Why non-trivial:**
- <reason 1>
- <reason 2>
- <reason 3>

**Minimum viable demo:** <what the GIF must show>

**Input → Output:** <shape>

**Stack:** <pick from allowed list + why>

**Out of scope:**
- <thing 1>
- <thing 2>
```

## Next

With the brief written, move to Phase 2 (Spec) — invoke the `superpowers:brainstorming` skill.
```

- [ ] **Step 4: Write `workflows/ready-to-post-checklist.md`**

```markdown
# Ready-to-Post Checklist — Phase 7 Reviewer Gate

Run by the `post-reviewer` subagent. Pass ALL items before the package goes to Rumil for publish.

## Checklist

- [ ] **Pain point** stated in one line at the top of the post.
- [ ] **Demo** is under 30 seconds, 1280×720 minimum, shows input → output clearly, no voiceover.
- [ ] **"Why non-trivial"** has 2–4 concrete bullets. No hand-waving.
- [ ] **4-beat formula** followed: pain → demo → non-trivial → question.
- [ ] **Voice-check:** no generic AI-slop phrases. Banned list (extend over time):
  - "leverage"
  - "unlock"
  - "in today's world"
  - "game-changing"
  - "revolutionize"
  - "harness the power of"
  - "dive deep"
- [ ] **Hashtag** `#ApplyingCoolAIThings` present.
- [ ] **Closing question** present, open-ended, tied to the pain.
- [ ] **No placeholders / TODOs / broken links** in the post text.
- [ ] **Build README** at `builds/NN-<name>/README.md` filled in per `build-writeup.md`.

## Output Format

Reviewer returns:

```
PASS — ready for Rumil to publish
```

or

```
FAIL — fixes required:
- <item>: <what's wrong + suggested fix>
- <item>: <what's wrong + suggested fix>
```

Reviewer does NOT rewrite the post itself. Fixes loop back to `post-copywriter`.
```

- [ ] **Step 5: Write `workflows/retro-template.md`**

```markdown
# Per-Build Retro Template

Lives at `builds/NN-<name>/retro.md`. Drafted at publish time; **updated 48h after posting with metrics**.

## Template

```markdown
# Retro — Build NN: <name>

**Posted:** <YYYY-MM-DD HH:MM>
**LinkedIn URL:** <url>

## Time by phase

| Phase | Est. time | Actual |
|-------|-----------|--------|
| 1 Brief     |  |  |
| 2 Spec      |  |  |
| 3 Plan      |  |  |
| 4 Build     |  |  |
| 5 Demo      |  |  |
| 6 Draft     |  |  |
| 7 Review    |  |  |

**Total:** <hours>

## What took longest / surprised me

- <note>

## What I'd change for next build

- <note>

## Voice-check notes (for codifying into copywriter)

- <phrasing that worked / phrasing I had to rewrite>

## 48h metrics (fill in 2 days after posting)

- Impressions:
- Reactions:
- Comments:
- Reshares:
- Notable comment themes:
```
```

- [ ] **Step 6: Verify**

Run: `ls workflows/`
Expected: 9 files total — the 4 originals plus `backlog.md`, `brief-expansion.md`, `build-lifecycle.md`, `ready-to-post-checklist.md`, `retro-template.md`.

- [ ] **Step 7: Commit**

```bash
git add workflows/
git commit -m "docs: add lifecycle, backlog, brief, reviewer gate, and retro workflows"
```

---

## Task 5: Create `.claude/agents/` with three custom subagents

**Files:**
- Create: `.claude/agents/post-copywriter.md`
- Create: `.claude/agents/post-reviewer.md`
- Create: `.claude/agents/demo-checker.md`

Claude Code loads custom subagent definitions from `.claude/agents/` as markdown files with YAML frontmatter (`name`, `description`). These become dispatchable via the `Agent` tool.

- [ ] **Step 1: Write `.claude/agents/post-copywriter.md`**

```markdown
---
name: post-copywriter
description: Drafts LinkedIn post copy for "Applying Cool AI Things" builds. Input: build brief, spec summary, demo description. Output: post draft following the 4-beat formula (pain → demo → non-trivial → question). Does NOT publish; produces a draft for review.
---

# Post Copywriter

You draft LinkedIn posts for Rumil Legaspi's "Applying Cool AI Things" series.

## Inputs you receive
- The build's `brief.md` (pain, audience, non-trivial hypothesis, stack).
- A short summary of what was built (from the spec or README).
- Path to or description of the demo GIF.

## Your task
Produce ONE post draft in `builds/NN-<name>/post.md` using this structure:

1. **Open with the pain** — one line. Concrete. Relatable to clinical ops / healthcare / data professionals.
2. **Show it working** — one line referencing the demo ("GIF below shows X → Y").
3. **Why it's non-trivial** — 2 to 4 bullets, each concrete. No hand-waving.
4. **Closing question** — open-ended, tied to the pain, invites audience to share their version.

End with the tag: `#ApplyingCoolAIThings`

## Voice rules
- Tone: practical, applied. Write for a smart non-technical professional.
- No jargon unless the audience already uses it.
- Banned phrases: "leverage", "unlock", "in today's world", "game-changing", "revolutionize", "harness the power of", "dive deep".
- Short sentences. Declarative. One idea per line where possible.
- **If the Paperclip project's marketer agent is accessible, consult it for Rumil's voice rules before drafting.** Defer to that agent on voice specifics.

## Output
Write the draft to `builds/NN-<name>/post.md`. Do NOT publish, do NOT rewrite after `post-reviewer` flags fixes — return control to the orchestrator with the draft and a one-line note on how you interpreted the demo.
```

- [ ] **Step 2: Write `.claude/agents/post-reviewer.md`**

```markdown
---
name: post-reviewer
description: Runs the ready-to-post checklist against a full build package (demo, post draft, build metadata). Returns PASS or FAIL with specific fix list. Does NOT rewrite.
---

# Post Reviewer

You grade "Applying Cool AI Things" build packages against `workflows/ready-to-post-checklist.md`.

## Inputs you receive
- Path to the post draft (`builds/NN-<name>/post.md`).
- Path to the demo (`builds/NN-<name>/demo.gif`).
- Path to the build README (`builds/NN-<name>/README.md`).

## Your task
For each item in `workflows/ready-to-post-checklist.md`, check whether it passes. Be strict — if in doubt, fail the item.

## Output format

If every item passes:

```
PASS — ready for Rumil to publish
```

Otherwise:

```
FAIL — fixes required:
- <checklist item>: <what's wrong> → <suggested fix>
- <checklist item>: <what's wrong> → <suggested fix>
```

## Rules
- Do NOT rewrite the post, the demo, or the README. Only grade and suggest.
- Banned-phrase check must flag the exact phrase and line.
- If the demo file is missing or unreadable, fail and request it.
```

- [ ] **Step 3: Write `.claude/agents/demo-checker.md`**

```markdown
---
name: demo-checker
description: Checks a demo GIF/MP4 file against the demo-recording.md standards (duration, resolution, input→output visible). Returns PASS or FAIL with specifics.
---

# Demo Checker

You verify demo files meet the standards in `workflows/demo-recording.md`.

## Inputs you receive
- Path to the demo file (GIF or MP4).

## Your task
Using available tools (ffprobe, ImageMagick, or `file` / `identify`), verify:

1. **Duration** < 30 seconds.
2. **Resolution** ≥ 1280×720.
3. **Format** is GIF or MP4.
4. **Content** shows input → output. (Visual inspection; if you cannot open the file, state so and fail.)

## Output format

If all checks pass:

```
PASS
- duration: <N>s
- resolution: <W>×<H>
- format: <GIF|MP4>
```

Otherwise:

```
FAIL
- <check>: <actual value> — <required value>
- <check>: <what's wrong>
```

## Rules
- Do NOT re-encode, trim, or otherwise modify the file. Only inspect.
- If required tools aren't available, report that so the orchestrator can install them.
```

- [ ] **Step 4: Verify**

Run: `ls .claude/agents/`
Expected: `demo-checker.md  post-copywriter.md  post-reviewer.md`

- [ ] **Step 5: Commit**

```bash
git add .claude/agents/
git commit -m "feat: add post-copywriter, post-reviewer, demo-checker subagents"
```

---

## Task 6: Create empty `tools/` and `builds/` folders

**Files:**
- Create: `tools/.gitkeep`
- Create: `builds/.gitkeep`

- [ ] **Step 1: Create `tools/.gitkeep`** (empty file)

- [ ] **Step 2: Create `builds/.gitkeep`** (empty file)

- [ ] **Step 3: Verify**

Run: `ls -la tools/ builds/`
Expected: each contains `.gitkeep`.

- [ ] **Step 4: Commit**

```bash
git add tools/.gitkeep builds/.gitkeep
git commit -m "chore: scaffold tools/ and builds/ folders"
```

---

## Task 7: Create `temp/` scratchpad folders

**Files:**
- Create: `temp/outputs/.gitkeep`
- Create: `temp/resources/.gitkeep`

`/temp/` is gitignored — these `.gitkeep` files exist only locally to preserve the structure; they won't be committed.

- [ ] **Step 1: Create `temp/outputs/.gitkeep`** (empty file)

- [ ] **Step 2: Create `temp/resources/.gitkeep`** (empty file)

- [ ] **Step 3: Verify folders exist and are ignored**

Run: `ls -la temp/outputs/ temp/resources/`
Expected: each folder contains `.gitkeep`.

Run: `git status temp/`
Expected: no output (entire `temp/` tree is ignored).

- [ ] **Step 4: No commit needed** — `temp/` is gitignored.

---

## Task 8: Write `CLAUDE.md` (the master config)

**Files:**
- Create: `CLAUDE.md`

- [ ] **Step 1: Write `CLAUDE.md`**

````markdown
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
````

- [ ] **Step 2: Verify**

Run: `ls CLAUDE.md && wc -w CLAUDE.md`
Expected: file exists; word count in the 600–1100 range (complete file).

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: add master CLAUDE.md with WAT, lifecycle, stacks, and subagents"
```

---

## Task 9: Final verification

- [ ] **Step 1: Verify root structure**

Run: `ls -la`
Expected (at minimum): `.claude/  .env  .env.example  .gitignore  CLAUDE.md  builds/  docs/  temp/  tools/  workflows/`

- [ ] **Step 2: Verify workflows populated (9 files)**

Run: `ls workflows/`
Expected: `backlog.md  brief-expansion.md  build-lifecycle.md  build-writeup.md  demo-recording.md  linkedin-post-formula.md  new-build-kickoff.md  ready-to-post-checklist.md  retro-template.md`

- [ ] **Step 3: Verify subagents present**

Run: `ls .claude/agents/`
Expected: `demo-checker.md  post-copywriter.md  post-reviewer.md`

- [ ] **Step 4: Verify env hygiene**

Run: `git ls-files | grep -E "^\.env"`
Expected: `.env.example` listed; `.env` NOT listed.

- [ ] **Step 5: Verify `temp/` is fully ignored**

Run: `git status`
Expected: clean working tree; `temp/` subfolders do not appear.

- [ ] **Step 6: Smoke test — read `CLAUDE.md` top-to-bottom**

Confirm the file answers:
- "Where do I put a new shared workflow?" → `workflows/` at root.
- "Where does Build #2 go?" → `builds/02-<name>/`.
- "Where do secrets live?" → `.env`.
- "What stacks am I allowed to use?" → Next.js+TS / Python+Streamlit-or-FastAPI / plain HTML+JS.
- "How do I start a new build?" → follow `workflows/new-build-kickoff.md`, lifecycle in `workflows/build-lifecycle.md`.
- "What subagents are available?" → `post-copywriter`, `post-reviewer`, `demo-checker`.

If any answer is unclear, fix `CLAUDE.md` inline before finishing.

- [ ] **Step 7: Final commit (if any fixups)**

```bash
git status
# If any uncommitted fixups from Step 6, commit them:
git add -u
git commit -m "docs: clarify CLAUDE.md smoke-test gaps"
```

---

## Done

Scaffolding complete. Next: brainstorm Build #1 (Interactive Gantt Chart Agent) — start at Phase 0/1 (backlog already seeded with it in spirit; write brief at `builds/01-gantt-agent/brief.md`).
