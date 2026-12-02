# Phase procedures

Each phase: **what the skill does**, **what this framework adds**, **fallback**. Commands are written short here; with the plugin, the user types them namespaced (`/mattpocock-skills:to-spec`).

**Fallbacks are only for when the mattpocock-skills plugin is not installed** (and the user chose not to install it). If it is installed, the user-only skills are reserved for the user: never reproduce their workflow yourself, even on request. Fallbacks write the same files in the same format as the real skill. Update `docs/STATUS.md` when every phase ends.

---

## §0 Setup (once per repository)

**When:** no `docs/STATUS.md`.

1. Check git: `git init` if needed. Check `git config user.email`; if empty, ask the user which name/email to use (never invent one or set it globally without asking).
2. `/setup-matt-pocock-skills` (user types) asks where issues live (recommend **local markdown** for solo projects with no remote; GitHub if there's a GitHub remote), writes `docs/agents/*.md`, and adds an `## Agent skills` block to `CLAUDE.md`. Grilling doesn't need it, so **don't stop here**: do the rest of Setup and the Plan phase first, then hand the user this command together with `/to-spec` at the end of Plan. Note it in STATUS.md Next action. Skip it if `docs/agents/issue-tracker.md` already exists.
   - Fallback (plugin not installed): create `docs/agents/issue-tracker.md` saying issues live in `.scratch/<feature>/` (spec at `spec.md`, tickets at `issues/NN-slug.md`, `Status:` line on top), `docs/agents/domain.md` saying single-context (`GLOSSARY.md` + `docs/adr/` at root), and the `## Agent skills` block in `CLAUDE.md` pointing at both.
3. Add the framework lines to the top of `CLAUDE.md` (templates.md). Edit the existing CLAUDE.md, don't replace it. Don't create a separate AGENTS.md when CLAUDE.md exists.
4. Create `docs/STATUS.md` (templates.md).
5. **New project:** make sure a test command works before any feature code. Prefer the language's built-in runner (`node --test`, `go test`, `pytest`) and give it a per-test timeout (e.g. `node --test --test-timeout=5000`, `pytest-timeout`), because an HTTP handler that never answers otherwise makes the suite hang instead of fail. Add one smoke test, run it, and put the run/test/typecheck commands in `CLAUDE.md` under `## Commands`. Add a pre-commit hook that runs lint/typecheck/test (call the `setup-pre-commit` skill if it's available — it's in Matt's `misc/` folder, not the plugin — otherwise set up husky / pre-commit / a git hook yourself, after asking). That's the guardrail `/retro` will look for. A plain git hook kept in the repo (e.g. `.githooks/pre-commit` + `git config core.hooksPath .githooks`) only runs once each clone has run that config command, so write the command into `CLAUDE.md` under `## Commands`. Prove the hook works: commit a deliberately failing test, check the commit is refused, then remove it.
6. **Adopt mode (existing code):** explore the codebase (Explore subagent for large repos). Add a short `## Where things live` list of navigation pointers to `CLAUDE.md` (a handful of lines, not a full map). Call `domain-modeling` if the domain has many terms, so `GLOSSARY.md` exists. List problems you noticed under "Known issues" in STATUS.md — don't fix them now. If there are no tests, the first ticket of the first feature is "add test runner + smoke test".
7. Commit: `chore: agentic-engineering setup`. Go to Plan.

---

## §1 Plan — agree on what and why

**Skill:** `grilling` (agent calls it; `/grill-me` is the user-typed alias). For an existing codebase with a glossary, suggest the user types `/grill-with-docs` instead, which also sharpens `GLOSSARY.md` and ADRs as decisions land.

Grilling works in rounds: numbered questions, each with a recommended answer, until every branch of the decision tree is settled. Push on the awkward cases (*"What if the email is already on the list?"*). Look up facts yourself; only ask the user for decisions.

**Framework adds:**
1. Pick a feature slug (`waitlist`, `stripe-billing`). Record `git rev-parse HEAD` as the **base commit** in STATUS.md — `code-review` needs a fixed point to diff against.
2. When the user confirms shared understanding, write `.scratch/<feature>/intent.md` (templates.md): goal, users, every decision as Q → A, out of scope. `/to-spec` synthesizes "the current conversation"; intent.md is what keeps that conversation alive if the spec gets written in a different session. If you're in a new session when `/to-spec` runs, tell the user to point it at intent.md: `/to-spec .scratch/<feature>/intent.md`.
3. Branch if the idea is still fuzzy: `research` (how do others solve it), `prototype` (throwaway spike to answer one question), or `/wayfinder` for a big effort.

**Gate:** user confirmed; intent.md written; base commit in STATUS. Next: user types `/to-spec`.

---

## §2 Spec — `/to-spec` (user types)

What it does: no new interview; it synthesizes the agreed decisions into a spec, proposes the **test seams** (the public interfaces tests will use — fewer is better, ideally one) and checks them with the user, then publishes it to the tracker (`.scratch/<feature>/spec.md` locally) as `ready-for-agent`.

**Fallback:** read intent.md, GLOSSARY.md and the code it touches. Agree seams with the user. Write `spec.md` with these sections: Problem Statement; Solution; User Stories (long numbered list, "As a <actor>, I want <feature>, so that <benefit>"); Implementation Decisions (modules, interfaces, schema, API contracts — no file paths or code); Testing Decisions (what a good test is here, which modules/seams, prior art); Out of Scope; Further Notes.

**Gate:** spec exists, seams agreed. Next: user types `/to-tickets`.

---

## §3 Tickets — `/to-tickets` (user types)

What it does: splits the spec into **tracer-bullet vertical slices** (each cuts through every layer and is verifiable on its own, sized for one fresh context window), prefactoring first, each with its **blockers**. Quizzes the user on granularity and blockers, then writes `.scratch/<feature>/issues/NN-slug.md` (or tracker issues). Wide renames/retypes use expand → migrate in batches → contract instead.

**Fallback:** same rules; per-ticket file:
```
# NN: <title>
**What to build:** end-to-end behaviour from the user's view
**Blocked by:** NN, NN | None (can start immediately)
**Status:** ready-for-agent
- [ ] acceptance criterion
```

**Framework adds:**
- **Observability check.** Look at each ticket's acceptance criteria. Can each one be checked through the agreed test seam once its blockers are done? If a criterion can only be seen through a later ticket (e.g. "stored with its join time" when listing comes last), tell the user and suggest moving the ticket that makes results visible earlier, or blocking the affected ticket on it. Otherwise those checks pile up on the last ticket untested. Do this before the user starts `/implement`.
- STATUS.md → phase Implement, next action = first frontier ticket and the exact command (`/implement .scratch/<feature>/issues/01-<slug>.md`).

**Gate:** user approved the breakdown. Next: user types `/implement <ticket>`.

---

## §4 Implement + Test — `/implement` (user types)

What it does: reads the ticket, works test-first via `tdd` at the agreed seams (one test → minimal code → repeat; red before green), runs typecheck and single test files as it goes and the full suite at the end, commits, then runs `code-review` and commits fixes on top.

**Framework adds (after each ticket):**
1. Close the ticket. On a real tracker, close the issue. On the local tracker, the `Status:` line may only hold the triage roles from `docs/agents/triage-labels.md` (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`): there is no `in-progress` or `done`, so don't write them (code review flags it). Instead:
   - leave `Status:` as it was;
   - tick every acceptance checkbox that's met; if a criterion moved to another ticket, say where, and add it to that ticket;
   - add `**Closed:** <date> in <commit>, <commit>` under the Status line;
   - append a `## Comments` entry: what review found, what was fixed, what was left to which ticket.

   A local ticket is open while it has no `**Closed:**` line; the frontier is the open tickets whose blockers are all closed.
2. If you added a domain concept, make sure `GLOSSARY.md` has it (call `domain-modeling`); if a real architectural choice was made, an ADR in `docs/adr/`.
3. STATUS.md: tickets done count, next frontier ticket + command, log line.
4. Out-of-scope discoveries → new ticket file with `Status: needs-triage`, not code.

**Fallback (agent does it):** call `tdd`, follow its loop for the ticket's acceptance criteria, run the full suite, commit `feat(<feature>): NN <title>`, then §5.

**Gate (per ticket):** tests green, full suite green, committed, ticket done. Repeat until the frontier is empty.

---

## §5 Review — `code-review` (agent can call; `/implement` already runs it)

What it does: diffs `git diff <base>...HEAD` and runs two parallel reviews: **Standards** (CODING_STANDARDS.md / CONTRIBUTING.md + a baseline of code smells) and **Spec** (does the code do what the spec/ticket asked). Reports both side by side.

**Framework adds:** at the end of a feature run it once more over the whole feature, using the base commit from STATUS.md as the fixed point. Tell both reviewers it's a whole-feature pass: each ticket was already reviewed alone, so they should look for what only shows up across tickets (drift between files, overlapping tests, every user story covered). Fix important findings (test first); turn the rest into tickets or open questions. Write `.scratch/<feature>/review.md` (templates.md): what was fixed, what was parked and where. That's the file `/retro` reads. Then STATUS.md → phase Retro.

**Gate:** every finding fixed or ticketed. Next: user types `/retro`.

---

## §6 Retro — `/retro` (user types)

What it does: looks back over the session and proposes improvements to the agent's **environment**, by severity: navigation pointers, automated checks (lint, types, tests, pre-commit/CI — a repo with no guardrail is itself a finding), coding standards (mechanical rules become checks; judgement calls go in `CODING_STANDARDS.md`, which the reviewer reads), trimming CLAUDE.md, tool economy, information access.

**Framework adds:** apply the improvements the user picks. Mark the feature `shipped` in STATUS.md, clear current feature and base commit. Ask what's next → Plan.

**Fallback:** same categories; turn each mistake from this feature into the cheapest check or rule that would have caught it ("validate email format on server" → a test or lint rule, not a sentence in CLAUDE.md).

---

## §∞ Maintain — something broke

**Skill:** `diagnosing-bugs` (agent calls it). Its core is building a **tight feedback loop** that goes red on this bug (failing test, curl script, CLI fixture, headless browser…), then hypothesize → instrument → fix → regression test.

**Framework adds:**
- Before starting, record the base commit in STATUS.md under the bug.
- The failing test that reproduced the bug stays as the regression test.
- Log root cause in one sentence in STATUS.md. If a missing check let it through, add it to Known issues for the next `/retro`.
- Incoming bug reports / feature requests from others → user types `/triage`.
- If the fix needs new behaviour, it's a feature → Plan.
- Same area keeps breaking → user types `/improve-codebase-architecture`.

---

## Session end / handoff

Always update STATUS.md: phase, ticket in progress and exactly where you stopped, uncommitted work, open questions. Commit.

If the user is moving to a fresh chat mid-phase, suggest they type `/handoff` (it writes a handoff doc to the OS temp folder with suggested skills). STATUS.md is the durable record; the handoff doc is the conversation summary.
