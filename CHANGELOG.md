# Changelog

Notable changes to /assemble. Versions follow [Semantic Versioning](https://semver.org/).

## 1.2.0 (2026-11-30)

### The skill

- **It keeps itself up to date.** Every run starts with a new Step 0: one pre-approved fetch of
  the latest `VERSION` from this repo. Nothing is said when it is current, or when the fetch
  fails, so the check never slows or stops a run. When a newer version is out, it asks once;
  on **Update now** it downloads that release into a temporary folder, checks it, swaps it in for
  `~/.claude/skills/assemble` (keeping the old copy until the new one is in place), and asks you
  to type `/assemble` again, so a run never mixes two versions. A copy kept anywhere else only
  gets a one-line notice. If the sandbox blocks the swap, it asks before trying outside it.
- The re-run menu no longer offers an upgrade you just turned down in the same run.

### Upgrading from 1.0 or 1.1

Update by hand once (README, "Updating"). From then on, `/assemble` offers each update itself.

## 1.1.0 (2026-11-02)

Lessons from the first real teams. Every change below is something a real team did differently
from 1.0's defaults in its first weeks.

### The skill

- **Your Chief can merge.** In its first session the Chief asks who merges: you keep clicking
  Merge, or you hand it to the Chief, who merges only after a READY verdict and the merge gate
  (`--match-head-commit <reviewed sha>`) and tells you after. Never on a repo whose owners merge.
- **A lighter process by default.** One strong self-check, then one review at the right tier;
  small things ride along with the next real PR; related small tasks share one PR; fewer
  messages. Quick reviews spot-check the claims a decision rests on instead of every row, and
  are upgraded to full only for what you will decide on.
- **One permission mode for every chat.** Doers now start in the accept-edits mode too: a
  message between chats in different modes can be held and expire undelivered.
- **Doers can open sooner.** Ask the Chief and the doers open before the setup PR merges; they
  wait with no task until it does.
- **A chat counts as open only when it says so.** The Chief reports "started, not yet confirmed"
  until a chat's first line arrives, since a start can fail silently.
- **When the sandbox blocks `gh`,** the Chief asks you once for a standing yes for this project's
  `gh` and `git fetch`/`git push`, records it as a decision and adds a "Traps" line.
- **Lessons only for mistakes likely to happen again** (a listed slip always counts); one-off
  review notes stay on their PR.
- **Four new slips to watch for**, from real lessons: part of an okayed scope dropped, an
  approval recorded as covering more than you were shown, a summary that says more than its
  findings, and a chat reported open before it was.

### Upgrading a team set up with 1.0

Your team keeps its own rules. To pick up any of these, tell your Chief which ones you want; it
updates `team/CHATS.md` and the role files by a pull request, like any rule change.

## 1.0.0 (2026-10-15)

First release.

### The skill

- `/assemble` sets up the employee method for a project: a Chief of Staff you talk to, the
  employee chats the project needs (Small, Standard or Full team, up to six), and a `team/`
  notebook every chat reads at the start of every session.
- Preflight checks git, gh, login, identity and push access before asking anything; nothing is
  written before one approval screen, and the setup lands as a pull request.
- New projects (empty folder, or files with no git) and existing repos (read-only scan, adopts
  existing notes files in place, at most three "needs your call" conflicts). Notes stay in the
  repo only when it is private, yours, not deploying from main and nobody else commits;
  otherwise they go in a separate private notes repo. Shared repos get findings-only review
  comments.
- The Chief is a thinking partner: options with a recommendation, decision briefings, reports by
  track. Employees may talk to each other directly; anything that matters reaches the Chief.
- One lessons list every chat reads; repeating a recorded lesson is a serious review finding.
  Log archive, glossary, and a "where this stands" page rewritten, never appended.
- Terminal launch lines and desktop app steps; on the desktop app the Chief can start his own
  team when the app offers it.
- Re-runs: `/assemble add <role>`, `retire <name>`, `check`.

### The repo

- Repository skeleton: README stub, LICENSE (MIT, plus a CC0 section for files the skill
  generates), CONTRIBUTING (inbound = outbound), this changelog, `.gitignore`.
- `skills/assemble/SKILL.md` with the v1 frontmatter; `metadata.version` and
  `skills/assemble/VERSION` are kept equal by `validate.sh`.
- Checks: `scripts/validate.sh` (frontmatter keys, name, description, line count, VERSION,
  plus a real YAML parse of the frontmatter), `scripts/leak-scan.sh` (generic patterns with an
  exact-string allowlist) and `scripts/denylist-scan.sh` (private denylist, fails closed, prints
  only file:line, matches phrases that wrap across lines, with `scripts/denylist-allow.txt` for
  reviewed one-line exceptions). Both scanners check file names too, fail on binary files unless
  listed in `scripts/binary-allow.txt`, and take an optional folder so a trusted copy can scan
  someone else's branch.
- `scripts/install-hooks.sh`: a pre-push hook that runs trusted copies of both scanners on every
  commit a push would send, as committed.
- CI on push and pull request: validate (YAML parse required), leak scan and a denylist job that
  fails closed when its secret is empty.
- `.github/pull_request_template.md` with the inbound = outbound licence checkbox, and
  `.gitattributes` so scripts check out with LF line endings on Windows.
