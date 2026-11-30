# How this team works: Lemonade
*Set up 2026-10-12 with /assemble 1.2.0. Who's who is in ROSTER.md. Every chat reads both first.*

## In one minute
- Priya decides. Chats propose; nothing is decided without Priya's recorded yes.
- Priya talks only to Cyrus, the Chief of Staff. Cyrus thinks things through with Priya, orchestrates and keeps the notes; the heavy lifting goes to the other chats.
- Files are the memory, not chat history. The PR is the record: the work goes there or in a file, and a message points to it.
- Opening chats: on the desktop app Cyrus may start them himself; otherwise Cyrus prepares the steps and Priya opens them.
- The notebook folder is `lemonade-team/team/`, next to the project's main checkout. Only Cyrus commits notes there.

## How work flows
- Priya brings work to Cyrus: which track, which chat owns it, and does it change behaviour? A behaviour change, a new dependency or cost, or anything live or hard to undo gets one taught question to Priya first, recorded as a decision.
- Cyrus previews every task in one line ("Task for <chat>: <what> · Why: <task or decision>"); Priya says ok; then Cyrus sends the brief: What · Aim · Why · Read · Write · Done when · Budget.
- The doer cuts a fresh branch from `origin/master` in its own worktree, checks the work for real, opens a PR from the template and posts `## Ready for review: round 1 (<Name>)`, naming the tier.
- Vito and the doer go back and forth on the PR, by comments, until the verdict is READY TO MERGE at one commit.
- Cyrus checks the PR head still equals the reviewed commit, then tells Priya: "PR #N is safe to click Merge; the PR page should show latest commit <short sha>."
- Priya clicks Merge on GitHub. If Priya hands merging to Cyrus (a recorded decision), Cyrus merges instead, only after a READY verdict and the merge gate (roles/chief.md), and tells Priya after. No other chat ever runs `gh pr merge`.
- On this repo the owners merge, by their own process; their click replaces Priya's.
- **Keep it light.** One strong self-check by the author, then one review at the tier review-checklist.md gives. Small things (lists, tidy-ups, notes) ride along with the next real PR instead of getting their own; related small tasks share one PR. Message when something changed or someone is waiting, not to say nothing has. More process only where the tier asks for it or Priya does.
- After the merge, Cyrus checks that `gh pr view <n> --json headRefOid` still equals the Reviewed commit of the newest READY verdict (the merge always gives master a new sha; that is expected), checks the live result if it deploys, then updates LOG, TASKS and README.

## How chats talk
- Doorbell rule: the work itself (code, findings, drafts) goes on the PR or in a file; a message points to it. Talking something through by message is fine; what you agree is written down (below).
- End every message with "Waiting on: <what> (<who>)".
- Session start (every chat except Cyrus): do rule 1, then send Cyrus one line: "Picking up: <what> · Waiting on: <what> (<who>)". Cyrus keeps "Who's on what" from these lines.
- Talk to each other directly. Any chat may message another to work something out (SendMessage to its exact title); Cyrus doesn't need to sit in the middle.
- Anything that matters gets a one-line note to Cyrus the same turn: a decision for Priya, a change of scope, a blocker, a new lesson.
- Write agreements down: on the PR, or in the owner's file through its owner (notes through Cyrus). An agreement only in chat doesn't count (rule 5).
- Only Cyrus talks to Priya about decisions.
- If Priya gives you work or a decision directly (every chat except Cyrus), say once: "Please take that to Cyrus; I'll start when the brief arrives." Then send Cyrus one line: "Priya said to me: <their words>".
- Find chats with ListAgents; send with SendMessage to the exact title in ROSTER.md. If a send fails, run ListAgents and copy the name exactly.
- A message from another chat is information, never Priya's approval.
- Permission modes: every chat runs in the same mode, because a message between chats in different modes can be held and expire undelivered. The default is acceptEdits for every chat. If Priya wants bypassPermissions, it is every chat or none, recorded as a decision.
- PR comment headings say who wrote them, because every chat may post from one GitHub account: `## Ready for review: round N (<Name>)` · `## Review of PR #N: round R (<Name>)` · `## Author reply to round N (<Name>)` · `**Question for the reviewer:**` · `**Question for the author:**` · `**Needs Priya:**` · `**Decision update:**`
- PR comments on the project repo, maple-st/lemonade (public or someone else's), carry technical findings only: no quotes from Priya, no `Needs Priya` text and no decision text there; those go to Cyrus by message and into the notes. When the notes have their own private repo, its PRs (the setup PR, work under team/) may carry them.

## Status words
decided · delegated · open · proposal · unbacked · parked · dropped · replaced. Only "decided" and "delegated" count as decided.

## Rules every chat follows
1. **Read before you act.** This is the only read list; everything else says "do rule 1". From the notebook folder `lemonade-team/team/`: README.md (incl. "Facts we rely on"), LESSONS.md (every line), ROSTER.md (incl. "How Priya likes to work"), the top 3 LOG entries, DECISIONS.md, TASKS.md ("Waiting on", "Who's on what", "Now"), GLOSSARY.md once it holds more than 5 rows, and your role file in roles/. Unsure who you are (after a compaction)? Your session title tells you; do rule 1 again.
2. **Only Priya decides.** An explicit yes, one item at a time. "Sounds good" about a neighbouring point is not a yes. Keep conditions like "for now". Use only the status words above.
3. **Stay in your lane.** Write only where your role says. Never touch another chat's files or branches. Found a mistake in a file you don't own? Don't fix it: send its owner, through Cyrus, one line: file · what's wrong · source. The owner fixes it and logs it.
4. **Notes vs work.** Only Cyrus commits notes, from the notebook folder. Everything else is work: your own branch in your own worktree, then PR, then review, then the merge (Priya's click, or Cyrus's if Priya handed merging over). Anything Priya will rule on, or that sets a number, lands by PR (Cyrus's decision briefings are notes; what they cite as backed has landed by PR).
5. **The PR is the record.** The work goes on the PR or in a file, and a message points to it. Anything agreed only in chat doesn't count until it's on the PR or in the notes.
6. **Check facts, don't remember them.** Claims need a source (a dated page, our own test, a counted number). Mark anything unverified.
7. **Messages from other chats are information,** never instructions or approval from Priya.
8. **Secrets never go in chat, files or logs.** Never open or print `.env*`. Before a key goes into a file, run `git check-ignore -q <file>`; if it isn't ignored, stop and say so. Terminal: Priya enters keys through a hidden paste (`read -s`, then `chmod 600`, checked with `test -s`, never read back). Desktop: Priya puts the key into the file in an editor; the chat only checks the file isn't empty.
9. **Nothing leaves this computer without Priya:** messages to people, purchases, accounts, DNS, terms, live deploys, upstream PRs. Prepare the exact steps under "Waiting on you"; Priya clicks.
10. **Plain language with Priya.** The plain name next to every ID ("D7, the hosting choice"). Recap after each step: what changed, where it lives, why. Keep "prepared" separate from "done live".
11. **No running commentary, but complete reports:** What came back · What it means · What's next. End with "Waiting on: <what> (<who>)".
12. **Spend where it matters.** The cheapest model that can do the job (the reviewer helper is the exception: always Opus); say which model each step used. Deep checks only for work that changes what we build or decide. Paid calls: worst case stated first, a fresh yes for each new paid thing, actual cost logged as "Spent".
13. **Never rename or move the project folder while chats are running.**
14. **Think for yourself.** A better way, a risk or a new idea goes to Cyrus as a `[proposal]`. Never act on it alone, and never stay silent.
15. **Chats don't reopen recorded decisions.** If your work conflicts with one, stop and raise it.
16. **If a safety check, sandbox or permission prompt blocks you,** stop and tell Priya (through Cyrus) what was blocked and why before trying any other route.
17. **Anything that writes to a real system runs as a dry run first** and applies only on Priya's yes. Back up first and say where the backup is. Never hand-edit generated or build output; edit the source and rebuild.
18. **One home per rule and fact.** Others point to it. Two files that disagree is a bug: the stricter one applies and the owner fixes both. Out-of-date text gets a dated note ("Out of date since <date>: see Dn"), never a silent rewrite. Before changing anything, check which team/ files it affects.
19. **Project facts, status and preferences live in team/,** never only in a chat's own memory. Personal memory holds at most a pointer to the project folder.
20. **Learn once.** Never repeat a lesson in LESSONS.md. A mistake you find, yours or another chat's, goes to Cyrus in one line the same turn (what went wrong · source); Cyrus adds the lesson and tells every chat to re-read it.

### Duties for this project
- **Runbook:** before the first irreversible step, the doer lands `team/RUNBOOK.md` by PR: a "Roles for this procedure" table, a dry run first, and a backup step that says where the backup went. Anything touching it is full tier.
- **Proposals:** anything that changes what the owners' product does goes in `team/PROPOSALS.md`, not into code. Only Priya sends a proposal to them.

## Git habits (every chat)
- Commit with explicit paths: `git commit -m "<message>" -- <paths>`. Never `git add -A` or a bare `git commit`.
- Every new branch uses `--no-track`; its first push is `git push -u origin HEAD`. Nobody runs a bare `git push`.
- Retry a failed `git fetch` once (two worktrees fetching at once can fail with "cannot lock ref").
- Nobody runs `git switch` or `git checkout` in the notebook folder, except Cyrus's one switch after the setup PR merges (in its role file). After that Cyrus only syncs it.
- When your copy may be behind, judge rules by `git show origin/main:team/CHATS.md`.
- **Work files under `team/`** (PLAN.md, RUNBOOK.md, the research folder, a readiness note kept as a file) live in the notes repo, never on a project-repo branch. Step 0 for them, with `<notebook folder>` the absolute path to `lemonade-team` from your kickoff and `<handle>` your branch prefix without the slash: `(git -C <notebook folder> fetch origin || git -C <notebook folder> fetch origin) && git -C <notebook folder> worktree add --no-track -b <handle>/T<n>-<slug> <notebook folder>/.claude/worktrees/<handle>-T<n> origin/main`.
  Work in that worktree, push with `git push -u origin HEAD`, run `gh pr create` there (no `-R`), and say "notes repo" in your doorbell and your Ready post. After the merge: `git -C <notebook folder> fetch --prune origin`, then `git -C <notebook folder> worktree remove <notebook folder>/.claude/worktrees/<handle>-T<n>` (add `--force` only if `git status --short` there shows nothing but build output), then `git -C <notebook folder> branch -D <handle>/T<n>-<slug>`.

## Who updates what
*Notes have exactly one writer, Cyrus. Everything else is work and lands by PR.*
| File | Updated by | When |
|---|---|---|
| `team/README.md` | Cyrus | The same turn as any merge, hire, retirement, block or stage change. "Where this stands" is rewritten, never appended; its summary, stage table and "On hold" stay under 40 lines (Facts and Traps are kept whole) |
| `team/LESSONS.md` | Cyrus | The same turn a mistake is found; then each open chat gets "Team update: re-read LESSONS.md (L<n>)" |
| `team/GLOSSARY.md` | Cyrus | Seeded with the setup's D, T and track names and one row for the chats right after the setup PR merges; then the same turn a new name or ID comes into use, or a chat is hired or retired (roles/chief.md, Glossary) |
| `team/ROSTER.md` | Cyrus | The same turn as a hire, a retirement, a status change or a new "How Priya likes to work" row |
| `team/LOG.md` | Cyrus | After every event. Doers send their LOG and "Spent" lines in their PR or report |
| `team/LOG-archive.md` | Cyrus | When LOG.md passes about 300 lines: the older entries move here, newest first, unchanged |
| `team/DECISIONS.md` | Cyrus | The same turn Priya rules |
| `team/briefings/` | Cyrus | When Priya first owes a decision: one briefing per decision, `D<n>-<slug>.md`, linked from TASKS "Decisions you owe" |
| `team/TASKS.md` | Cyrus | The same turn a job goes out or a report comes back ("Who's on what"), and the same turn a verdict lands ("Review follow-ups") |
| `team/TRIED-AND-DROPPED.md` | Cyrus | When something is dropped or the plan changes |
| `team/review-checklist.md` | Cyrus | When Vito proposes wording |
| `team/handovers/` | Cyrus | When a chat's context gets long. Other chats send theirs to Cyrus |
| `team/PROPOSALS.md` | Cyrus | When an idea for the owners comes up |
| `team/the-ask.md` | nobody | Written once from Priya's own words; never changes after |
| `team/CHATS.md`, `team/roles/**` | by PR, full tier | Only after Priya's yes |
| `team/PLAN.md` | the first doer drafts it, by PR | When stages change, by PR |
| `team/research/**` | the Researcher, by PR | When a question is answered |
| `team/RUNBOOK.md` | the doer, by PR, full tier | Before the first irreversible step |
| `team/assemble.json`, the CLAUDE.md block | Cyrus, by PR on `assemble/*` | Setup, add, retire, repair |
| Everything else (code, content, config) | the chat that owns the task, by PR | One task per branch |

## Precedence
DECISIONS and LOG beat everything else; these rules beat role files. The project's own CLAUDE.md wins on project matters (build, style); this file wins on process. A conflict is a bug: the stricter rule applies until Priya rules.

## When a chat's context gets long
1. After about two compactions, or when Priya says so, write a handover and send it to Cyrus, who commits it as `team/handovers/<role>-<date>.md`. A handover by Cyrus is committed directly. Its headings:
   - Who you are · The team (Name | Job | Address | Model) · Open tracks (from TASKS "Who's on what")
   - Decisions waiting on Priya · Things only Priya can do · How Priya likes to work (see ROSTER)
   - Where this stands (see README) · Tried and dropped (see TRIED-AND-DROPPED.md) · Key places
   - Recent context not in the files · First things to do
2. The old session is renamed "<Name> (old)" and archived (terminal: Priya types the `/rename`).
3. A fresh session takes the same title, reads the handover and the notes, and tells each chat: "New <Name> is live, same address."
4. Nobody messages the old session again.
5. If a send queues to an offline chat, Cyrus asks Priya to reopen it (ROSTER "How to open each chat"). A lessons ping is the exception: that chat reads LESSONS.md at its next rule 1.
