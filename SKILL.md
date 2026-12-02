---
name: agentic-engineering
description: Organizing framework for building larger software projects with an AI agent so the codebase stays navigable months later. Conductor on top of Matt Pocock's skills (grill-me, to-spec, to-tickets, implement, tdd, code-review, retro, diagnosing-bugs): it works out which phase the project is in and which skill to run next. Use it whenever the user starts, plans, or continues a non-trivial coding project (an app, SaaS, API, multi-file tool, anything with more than one feature or that will live longer than a day), asks to add a feature, fix a bug, or refactor in an existing project, or says things like "build me an app", "let's start a new project", "add X to my app", "what should I do next", "the agent keeps getting lost", "vibe coding got messy". Also use when the repo contains docs/STATUS.md or .scratch/. Skip it for one-off scripts, single-file snippets, or questions that don't change code.
---

# Agentic Engineering Framework

**The problem it solves:** vibe coding works for a week. After a month the agent has no memory of *why* anything exists, every new feature breaks two old ones, and nobody can find their way around. The fix is a **file chain**: every phase leaves a file the next phase reads. The agent never has to remember; it reads.

> **Rule zero:** the result of each step is the start of the next one. No code without a ticket. No ticket without a spec. No spec without an agreed intent.

This skill is the **conductor**. The actual work in each phase is done by Matt Pocock's skills (`mattpocock-skills` plugin; install with `claude plugin install mattpocock-skills@claude-plugins-official`). This skill decides *which one is next*, keeps `docs/STATUS.md` current, and fills the gaps between them.

## The cycle (one loop per feature)

```
        ┌──────────── 1. PLAN ─────────────┐
        │   /grill-me → intent.md          │
 6. RETRO                                2. SPEC
 /retro → checks, standards       /to-spec → spec.md
        │                                   │
 5. REVIEW                               3. TICKETS
 code-review (inside /implement)   /to-tickets → issues/NN-*.md
        └──── 4. IMPLEMENT + TEST ──────────┘
              /implement (calls tdd: red → green, then code-review, commits)

 Something broke anytime? → MAINTAIN: diagnosing-bugs → feedback loop → fix → regression test
```

## Who starts each skill

Some of Matt's skills are **user-only** (`disable-model-invocation: true`): the agent cannot call them, the user has to type the command. Others the agent calls itself with the Skill tool. Get this right; it's the main thing this skill is for.

| # | Phase | Skill | Started by | Leaves |
|---|-------|-------|-----------|--------|
| 0 | Setup (once per repo) | this skill's Setup (agent), then `/setup-matt-pocock-skills` before the first `/to-spec` | agent, then **user types** | `docs/STATUS.md`, `CLAUDE.md`; `docs/agents/*.md` + `## Agent skills` block |
| 1 | Plan | `grilling` (same as `/grill-me`) | **agent** | `.scratch/<feature>/intent.md` (written by this skill) |
| 2 | Spec | `/to-spec` | **user types** | `.scratch/<feature>/spec.md` (or a tracker issue) |
| 3 | Tickets | `/to-tickets` | **user types** | `.scratch/<feature>/issues/NN-slug.md` (or tracker issues) |
| 4 | Implement + Test | `/implement` (calls `tdd`) | **user types** | code + tests, commits |
| 5 | Review | `code-review` (per ticket inside `/implement`, then once over the whole feature) | **agent** | fixes, new tickets, `.scratch/<feature>/review.md` |
| 6 | Retro | `/retro` | **user types** | automated checks, `CODING_STANDARDS.md`, nav pointers |
| ∞ | Maintain | `diagnosing-bugs` (+ `/triage` for incoming issues) | **agent** (`/triage`: user) | regression test + fix |

Side skills:
- **Agent can call:** `research`, `prototype` (open questions before building), `domain-modeling` (updates `GLOSSARY.md`, ADRs), `codebase-design` (module/seam vocabulary), `writing-for-agents`.
- **User types:** `/grill-with-docs` (grilling that also updates GLOSSARY/ADRs; good for existing projects), `/wayfinder` (big fuzzy effort → map of questions), `/improve-codebase-architecture` (code getting tangled), `/handoff` (moving to a new chat), `/wait-what`, `/teach` (user is confused).

**Command names.** With the plugin installed, commands are namespaced: tell the user to type `/mattpocock-skills:to-spec`, `/mattpocock-skills:implement`, etc. (The short names in this file are just for reading.) If the skills were installed some other way (e.g. copied into `~/.claude/skills`), the short form `/to-spec` works instead; check which names your skill list shows.

**Is the plugin installed?** If agent-callable skills like `mattpocock-skills:grilling` or `mattpocock-skills:tdd` appear in your available skills, it is, and the user-only ones exist too even though you can't see them.

**Version differences.** Plugin versions differ. Some don't ship `retro` yet; if the user types it and it isn't found, the retro fallback in phases.md applies (that skill is missing, so it isn't reserved). When `/setup-matt-pocock-skills` has run, `docs/agents/domain.md` is the source of truth for the glossary file name.

**When a phase needs a user-only skill:** finish what you can, update `docs/STATUS.md` (its Next action holds the exact command), then tell the user exactly what to type, e.g. *"Next: type `/mattpocock-skills:to-spec .scratch/waitlist/intent.md`. It turns what we agreed into `.scratch/waitlist/spec.md`."*
- **Plugin installed:** never do that step yourself or reproduce its workflow by other means, even if the user asks you to. Claude Code reserves these skills for the user, and the tool says so if you try. Explain that in one sentence and hand them the command.
- **Plugin not installed:** suggest installing it (`claude plugin install mattpocock-skills@claude-plugins-official`). If the user doesn't want to, run the fallback in [references/phases.md](references/phases.md), which produces the same files in the same format.

## Step 1 every time: find where we are

At the start of every session and every new request in a project:

1. Read `docs/STATUS.md` (it's normally auto-loaded via `CLAUDE.md`). It names the current feature, phase, base commit, and next action.
2. No `docs/STATUS.md`?
   - **Empty or new repo** → Setup (phases.md §0), then Plan.
   - **Existing code without the framework** (vibe-coded) → Setup in *adopt mode*, then continue with the request.
3. Classify the request:
   - New feature / behaviour change → new loop at **Plan**; pick a feature slug.
   - "Continue" / "what's next" → resume from `STATUS.md`.
   - Bug → **Maintain**.
   - Tiny change (typo, copy, config value, < ~20 lines, no new behaviour) → just do it, run tests, add a line to the STATUS log.
4. Check the gate: does the previous phase's file exist and is it complete? If not, go back. Say so plainly: *"There's no spec for this yet, so the next step is `/to-spec`."*
5. Tell the user in one line: **phase → skill → file it produces → who starts it.** Then do it, or hand them the command.

## Repository layout

Matt's layout (local-markdown tracker shown; with GitHub/GitLab the spec and tickets are issues instead) plus the framework files marked ★:

```
CLAUDE.md                 # "follow agentic-engineering", @docs/STATUS.md import, "## Agent skills" block
docs/STATUS.md            # ★ where are we: feature, phase, base commit, next action, log
docs/agents/              # tracker + domain config written by /setup-matt-pocock-skills
GLOSSARY.md               # domain terms, created lazily by domain-modeling. Older plugin versions call it
                          #   CONTEXT.md: use whichever name docs/agents/domain.md says
docs/adr/                 # architecture decisions
CODING_STANDARDS.md       # judgement-call rules, read during review (grows from /retro)
.scratch/<feature>/
  intent.md               # ★ decisions from grilling, so /to-spec works in a later session
  spec.md                 # /to-spec
  issues/01-<slug>.md     # /to-tickets, one per ticket, Status line on top
  review.md               # ★ whole-feature review: fixed vs parked; input for /retro
```

Templates for the ★ files are in [references/templates.md](references/templates.md).

## Non-negotiable rules

1. **One ticket at a time.** Work the frontier (tickets whose blockers are done) one by one. No "while I'm here" edits — new ticket instead.
2. **Test first, at agreed seams.** Red → green via `tdd`. A ticket without a passing test isn't done.
3. **Files are memory.** Anything decided in chat that matters later goes into a file (intent, spec, ticket, GLOSSARY, ADR). Chat is lost; files aren't.
4. **STATUS.md at every phase change and at session end.** A fresh agent with zero context must be able to continue from it alone.
5. **Use the glossary's words.** Read `GLOSSARY.md` and relevant ADRs before exploring; flag contradictions with ADRs instead of silently overriding.
6. **Keep CLAUDE.md small.** It holds navigation pointers, not essays. Lessons become automated checks first, `CODING_STANDARDS.md` second.
7. **Small slices.** Each ticket fits one fresh context window. Split anything bigger.
8. **Ask, don't assume, during Plan.** Ambiguity is cheapest to fix before the spec.

## Phase gates

- **Plan done:** grilling frontier empty, user confirmed shared understanding, `intent.md` written, base commit recorded in STATUS.
- **Spec done:** spec exists with user stories, implementation and testing decisions (incl. seams), out of scope.
- **Tickets done:** user approved the breakdown; each ticket is a vertical slice with acceptance criteria and blockers.
- **Implement done (per ticket):** its tests pass, full suite passes, committed, ticket closed (local: boxes ticked + `**Closed:**` line, see phases.md §4; tracker: issue closed).
- **Review done:** whole-feature review run; every finding fixed, ticketed, or recorded as an open question; `review.md` written.
- **Retro done:** user picked which improvements to apply and they're applied, or noted "nothing new".

## How to talk to the user

The user may not know the framework. Guide them like a lead engineer:
- Start each phase change with a marker: **`Phase 2/6 · Spec · type /mattpocock-skills:to-spec → .scratch/waitlist/spec.md`**.
- Batch the hand-offs: when the user has to type something, give every command needed to get to the next agent-run step in one message, in order (e.g. the one-time setup command and then `/to-spec`).
- At the end of each phase, say what's next and who starts it.
- If they want to skip a phase ("just code it"), say the cost in one sentence and offer the light version (short spec, 2 tickets). If they insist, comply and record the skip in STATUS.md.

Detailed per-phase steps, including fallbacks, are in [references/phases.md](references/phases.md).
