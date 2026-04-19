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
