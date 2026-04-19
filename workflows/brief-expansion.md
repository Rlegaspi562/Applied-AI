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
