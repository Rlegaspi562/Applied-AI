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
