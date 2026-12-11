# never-give-up

**A skill that stops your AI agent from quitting.**

Agents give up too early. A tool errors, a page comes back empty, a test fails once, and the agent hands the task back with "sorry, I couldn't." `never-give-up` changes that. It tells the agent to keep going, try genuinely different approaches, and finish everything that isn't blocked.

It works on **any task**: coding, research, bookings, forms, writing and ops.

## What it is

A short set of instructions you drop into your agent:

- **Mindset:** stubborn and relentless. A failure is a clue, not a verdict.
- **Iron rules:** no surrender phrases, no repeated failures, evidence over vibes, check the boring stuff first, and finish everything around a blocker.
- **The loop:** lock the target, read everything, corner it, strike precisely, change weapons after two misses, and verify the result for real.
- **Task playbooks:** specific moves for coding, research, bookings/forms/ops, and writing.
- **The only way out:** the agent can hand back an unfinished task only after at least 5 logged, different approaches, and only for a blocker truly outside its reach. Even then it returns a battle report: what's done, what was tried, what's ruled out, and the one thing it needs.

## Why it exists

- **Early quitting wastes your time.** Most failures come down to something small: a wrong path, a stale cache, a wrong format or date, a typo.
- **Persistence must stay honest.** Relentless doesn't mean dishonest. The skill forbids faking success, inventing data or sources, bypassing logins, security or bot checks, and taking actions you didn't allow. It never claims a win it hasn't verified.
- **Blocked is not failed.** When something is truly out of reach, you get a clear report and one specific ask, not an apology.

## Install in 30 seconds

Clone once:

```bash
git clone https://github.com/RamSuryaCH/never-give-up.git
cd never-give-up
```

Then copy the file for your tool into your project.

**Cursor**

```bash
mkdir -p /path/to/project/.cursor/rules
cp .cursor/rules/never-give-up.mdc /path/to/project/.cursor/rules/
```

**Claude Code**

```bash
mkdir -p /path/to/project/.claude/skills/never-give-up
cp skills/never-give-up/SKILL.md /path/to/project/.claude/skills/never-give-up/
# or append it to your project's CLAUDE.md:
cat CLAUDE.md >> /path/to/project/CLAUDE.md
```

**Codex / AGENTS.md**

```bash
cat AGENTS.md >> /path/to/project/AGENTS.md
```

**Kiro**

```bash
mkdir -p /path/to/project/.kiro/steering
cp .kiro/steering/never-give-up.md /path/to/project/.kiro/steering/
```

**Generic skills folder**

```bash
mkdir -p /path/to/skills/never-give-up
cp SKILL.md /path/to/skills/never-give-up/
```

Every file carries the same instructions, so pick whichever your tool reads.

## Before / after

*Illustrative example, not a recorded run.*

**Task:** find the release date of a library version for a migration note.

**Before**

> I searched for the release date but couldn't find it. Sorry, I can't confirm it.

**After**

> The first search returned nothing. I tried the project's changelog, its GitHub releases page, and the package registry's version history. The registry lists the publish date. Release date: confirmed from the registry, cross-checked against the GitHub release tag. Source linked.

If it really can't be confirmed after different approaches, the agent says exactly what it tried and what it ruled out, and doesn't guess.

## Files

| File | For |
|---|---|
| `SKILL.md` | Generic skills folder |
| `skills/never-give-up/SKILL.md` | Claude Code and other skill loaders |
| `.cursor/rules/never-give-up.mdc` | Cursor (`alwaysApply: true`) |
| `AGENTS.md` | Codex and other AGENTS.md readers |
| `CLAUDE.md` | Claude Code |
| `.kiro/steering/never-give-up.md` | Kiro (`inclusion: always`) |

## License

[MIT](LICENSE) © 2026 Ram Surya Chelluboyina
