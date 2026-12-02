# Agentic Engineering Skill

A [Claude Code](https://claude.com/claude-code) skill that keeps AI-built projects organised, so the agent can still find its way around the code months later.

## The problem

Vibe coding works for a week. After a month the agent has no memory of *why* anything exists, every new feature breaks two old ones, and nobody (human or agent) can find their way around.

## The idea

Build every feature in the same six steps. **Each step leaves a file, and the next step reads it.** The agent never has to remember: it reads.

| # | Step | Skill | Started by | Leaves |
|---|------|-------|-----------|--------|
| 1 | Plan | `grilling` | the agent | `.scratch/<feature>/intent.md` |
| 2 | Spec | `/to-spec` | you | `.scratch/<feature>/spec.md` |
| 3 | Tickets | `/to-tickets` | you | `.scratch/<feature>/issues/NN-<slug>.md` |
| 4 | Implement + test | `/implement` (uses `tdd`) | you | code and tests, one ticket at a time, test first |
| 5 | Review | `code-review` | the agent | fixes, new tickets, `.scratch/<feature>/review.md` |
| 6 | Retro | `/retro` | you | automated checks, `CODING_STANDARDS.md` |
| ∞ | Something broke | `diagnosing-bugs` | the agent | a regression test and the fix |

`docs/STATUS.md` always says which feature and step you're on, and the exact command to type next. `CLAUDE.md` loads it into every new session, so a fresh chat picks up where the last one stopped.

This skill is the **conductor**. The work inside each step is done by [Matt Pocock's skills](https://github.com/mattpocock/skills). This skill decides which one comes next, keeps `STATUS.md` up to date, and fills the gaps between them.

## Install

1. Install Matt Pocock's skills plugin:

   ```
   claude plugin install mattpocock-skills@claude-plugins-official
   ```

2. Clone this repo into your personal skills folder:

   ```
   git clone https://github.com/claudeusergg/Agentic-Engineering-Skill ~/.claude/skills/agentic-engineering
   ```

   On Windows that folder is `%USERPROFILE%\.claude\skills\agentic-engineering`.

3. Restart Claude Code. The skill is now available in every project.

## Use

Start or continue a project the normal way, for example *"build me an app that…"*, *"add X to my app"*, or *"what should I do next?"*. The skill loads by itself for anything larger than a one-off script.

Some of Matt's skills can only be started by you, not by the agent (`/to-spec`, `/to-tickets`, `/implement`, `/retro`, …). When a step needs one, the agent stops and tells you the exact command to send. With the plugin installed the commands are namespaced, e.g. `/mattpocock-skills:to-spec`.

## Files

- `SKILL.md`: the cycle, who starts each step, the rules, and the phase gates.
- `references/phases.md`: what to do in each step, plus fallbacks for when the plugin isn't installed.
- `references/templates.md`: templates for `STATUS.md`, `intent.md`, `review.md` and `CLAUDE.md`.

## License

[MIT](LICENSE). Matt Pocock's skills, which this skill runs on, are a separate project with their own license.

## How it was tested

The skill was run end to end on a small waitlist API: all six steps, four tickets, per-ticket and whole-feature reviews, and a retro. The test found nine problems in the skill itself, which are fixed in this version. In the project, the tests caught two real bugs before any user would have hit them: a request that crashed the server, and a leaked owner list when no token was configured.
