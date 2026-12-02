# Framework file templates

Only the files this framework adds. Everything else (spec, tickets, `docs/agents/*`, GLOSSARY, ADRs, CODING_STANDARDS) is written by Matt's skills in their own format; see the fallbacks in phases.md.

Keep these short: STATUS.md is loaded into every session, so every line costs attention.

---

## CLAUDE.md (top of file; keep whatever else is there, incl. the `## Agent skills` block)

`@docs/STATUS.md` is a Claude Code import: the file is loaded into every new session automatically.

```markdown
This project follows the agentic-engineering skill (Plan → Spec → Tickets → Implement → Review → Retro). Load it before changing any code.

@docs/STATUS.md

## Commands
- Run:   <cmd>
- Test:  <cmd>
- Typecheck/lint: <cmd>
```

---

## docs/STATUS.md

```markdown
# Status

**Current feature:** waitlist  (.scratch/waitlist/)
**Phase:** Implement (4/6)
**Base commit:** 64c2363   # fixed point for code-review; set at Plan start
**Next action:** user types `/mattpocock-skills:implement .scratch/waitlist/issues/02-list-signups.md`
**Updated:** YYYY-MM-DD

## Features
| Feature | Phase | Notes |
|---------|-------|-------|
| waitlist | Implement | 1/2 tickets done |

## Open questions for the user
- …

## Known issues (not yet ticketed; input for /retro)
- …

## Log
- YYYY-MM-DD — waitlist: ticket 01 done (signup endpoint)
```

---

## .scratch/<feature>/review.md

Written after the whole-feature code review. It's the input to `/retro`.

```markdown
# Feature review: <feature>

Whole feature, `git diff <base>...HEAD`, reviewed YYYY-MM-DD by code-review (Standards + Spec).

**Result:** <blocking or not; are all user stories tested through the seam?> Fixed in <commit>; the rest parked below.

## Fixed
- <finding> → <what changed>

## Parked
- <finding> → ticket NN / open question in STATUS.md / for the retro
```

---

## .scratch/<feature>/intent.md

Written at the end of grilling. It is the record `/to-spec` synthesizes from when the conversation is gone.

```markdown
# Intent: <feature>

**Goal:** <what & why, 1–2 sentences>
**Users:** <who>

## Decisions (from grilling)
- Q: What if the email is already on the list? → A: say "already on the list", store no duplicate, case-insensitive.
- Q: …

## Out of scope
- …

Confirmed by user: YYYY-MM-DD
```
