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
