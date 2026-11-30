<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" alt="Assemble: you talk to your Chief of Staff, who runs a Builder, a Reviewer and a Researcher, all sharing one team notebook" width="100%">
</picture>

<h3>Run any project with a small team of named Claude chats.<br>You talk to one of them: your Chief of Staff.</h3>

[![release](https://img.shields.io/github/v/release/Hrixay/assemble?color=d97757&label=release)](https://github.com/Hrixay/assemble/releases)
[![checks](https://github.com/Hrixay/assemble/actions/workflows/ci.yml/badge.svg)](https://github.com/Hrixay/assemble/actions/workflows/ci.yml)
[![licence](https://img.shields.io/badge/licence-MIT-2ea043)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-terminal%20%7C%20desktop-1f1d1a)](https://claude.com/claude-code)
[![stars](https://img.shields.io/github/stars/Hrixay/assemble?style=flat&color=3b82c4)](https://github.com/Hrixay/assemble/stargazers)

[**Quick start**](#quick-start) · [How it works](#how-it-works) · [What it feels like](#what-it-feels-like) · [Example team](docs/example-lemonade/) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

</div>

---

One Claude chat doing everything forgets what was decided, mixes jobs and repeats its mistakes.
Ten chats with no structure is worse. **assemble** sets up the structure: a Chief of Staff you
talk to, a few employee chats that each have one job, and one shared notebook that every chat
reads before it does anything.

> Claude Code can now run a team of chats. **assemble is how they work together.**

## Highlights

- 🧭 **One contact.** You only talk to your Chief. It thinks ideas through with you, gives you
  options with a recommendation, and runs the rest of the team.
- 🗂️ **A memory that doesn't fade.** Decisions, tasks, lessons and "where this stands" live in a
  `team/` notebook every chat reads at the start of every session. Nobody needs the project
  explained twice.
- 🔍 **Every change checked.** Work lands as a pull request, reviewed by a chat that didn't
  write it. You click Merge, or let your Chief merge once a change has passed review.
- 🧠 **Mistakes made once.** A mistake becomes a lesson the same day, and repeating it is a
  serious review finding.
- 🪶 **Light by default.** One strong self-check and one review per piece; small things ride
  along. More process only where it pays.
- 🔒 **Safe on real repos.** A read-only look around first, nothing written until you approve
  one screen, and notes kept in a separate private repo when your project is live, public or
  someone else's.

## Quick start

**1. Install it: just ask Claude.** Open Claude Code (terminal or desktop app) and paste:

```text
Install the assemble skill for Claude Code from https://github.com/Hrixay/assemble.
Clone it with git (git clone --depth 1 https://github.com/Hrixay/assemble.git ~/.assemble-src),
then copy its skills/assemble folder to ~/.claude/skills/assemble, replacing any older copy.
If git isn't available, download the latest release's source zip instead. If a permission or
sandbox prompt appears, show me what it is and wait for my OK. Tell me when I can type /assemble.
```

<details>
<summary>Prefer to install by hand?</summary>

**Terminal:**

```bash
git clone --depth 1 https://github.com/Hrixay/assemble.git ~/.assemble-src
mkdir -p ~/.claude/skills && cp -R ~/.assemble-src/skills/assemble ~/.claude/skills/assemble
```

**Desktop app:** on the [Releases page](https://github.com/Hrixay/assemble/releases), download
the latest "Source code (zip)", unzip it, and copy its `skills/assemble` folder into
`~/.claude/skills/` (Mac: Finder → Go → Go to Folder… → `~/.claude/skills`; Windows:
`%USERPROFILE%\.claude\skills`).

If `/assemble` doesn't show up afterwards, restart Claude Code.

</details>

**2. Run it in your project.** Open Claude Code in your project's folder, or in an empty folder
for a brand-new idea, and type:

```text
/assemble
```

**3. Talk to your Chief.** When setup is done, it tells you how to open your Chief of Staff.
From then on, that's the only chat you need. On the desktop app the Chief can start the rest of
the team himself.

## How it works

```mermaid
flowchart TD
    You(["You"]) <--> Chief["Chief of Staff<br/><i>your only contact</i>"]
    Chief --> Builder["Builder"]
    Chief --> Reviewer["Reviewer"]
    Chief --> Researcher["Researcher"]
    Builder <-.-> Reviewer
    Builder <-.-> Researcher
    Builder & Reviewer & Researcher & Chief --- Notebook[("team/ notebook<br/>the ask · log · decisions<br/>tasks · lessons · who's who")]
```

- **You only talk to the Chief.** It brings you the research and the decisions only you can
  make, one at a time, in plain words.
- **The employees do the work.** Each has one job, a list of things it never does, and a place
  it is allowed to write. They talk to each other directly to sort things out; anything that
  matters reaches the Chief.
- **The notebook is the memory.** Chats forget; files don't.

## What it feels like

A moment from the fictional [lemonade stand example](docs/example-lemonade/), where Priya runs the
website with Cyrus (Chief), Vito (Reviewer), Rhea (Researcher) and Dara (Designer):

```text
Priya  people keep asking if they can order ahead. is it worth doing?

Cyrus  Good question to settle before anyone builds anything. Rhea can count how often
       people asked and when the favourites sold out, from the last 8 Saturdays.
       Task for Rhea: are pre-orders worth it? · Why: your ask. OK to send?

Priya  yes

  ...  Rhea's report lands as PR #3; Vito reviews it; it merges.

Cyrus  It's in: 23 people asked in 8 Saturdays, and the two favourites sold out before 2 pm
       on 5 of them. Not known: whether they'd pay ahead.
       Decision D4: send the committee a no-payment trial proposal now, or wait?
       My leaning: send it now (the committee can still say no). Your call.
```

Every number in that reply has a source in the notebook, the decision gets your words recorded
verbatim, and the next chat that opens reads all of it first.

## What happens when you type `/assemble`

1. **It checks your setup** (git, GitHub login) before asking anything. If a newer version of
   /assemble is out, it offers to update itself first.
2. **It asks: new project or existing?**
3. **It gets to know the project.** For a new one, a few short questions about what you're
   making. For an existing one, a read-only look around the repo.
4. **It proposes a team** sized to the project, with three name ideas for each employee. You
   approve the team and pick the names.
5. **It shows you every file it will write.** Nothing is written until you say yes, and the
   setup itself arrives as a pull request.
6. **It hands you to your Chief.**

## Your team

| Team | Chats | Good for |
|---|---|---|
| **Small** | Chief + one doer (a fresh helper checks each change) | small projects, weekend ideas |
| **Standard** | Chief + doer + a Reviewer chat | most projects |
| **Full** | Standard + a Researcher, Designer, Editor, Analyst or a role of your own | big or research-heavy work |

The doer is whatever your project needs: a Builder for code, an Editor for writing, an Analyst
for data. Up to six chats. Add or retire one later with `/assemble add` and `/assemble retire`.

## The notebook

Everything lives in one `team/` folder:

| File | What it holds |
|---|---|
| `the-ask.md` | your original request, word for word, never edited |
| `README.md` | where things stand right now |
| `DECISIONS.md` | every decision, in your own words |
| `TASKS.md` | what's left, who's on what, and what's waiting on you |
| `LOG.md` | what happened, newest first |
| `LESSONS.md` | mistakes not to repeat |
| `ROSTER.md` · `CHATS.md` | who's who, and the rules every chat follows |
| `roles/` | one job description per chat |

It also adds a short block to your `CLAUDE.md` so every chat loads the rules, and a pull request
template. If your repo is live, public or shared, the notebook goes in a separate private repo
next to it instead, so a note can never trigger a deploy or be seen publicly.

See [`docs/example-lemonade/`](docs/example-lemonade/) for a fictional project with every file
filled in.

## The rules that make it work

| Rule | Why |
|---|---|
| You talk to the Chief only | one clear picture instead of five chats |
| Only you decide | chats propose; a decision exists only when you said yes |
| The notebook is the memory | chats forget; files don't |
| Every change is a pull request, checked by someone who didn't write it | you click Merge, or hand merging to your Chief |
| The PR is the record, a message is only the doorbell | anything agreed is written down |
| Lessons are written down the same day | the same mistake isn't made twice |

## What's new in 1.2

- **It keeps itself up to date.** Every run starts with one quick look for a newer version. If
  there is one, it asks first, swaps it in, and you type `/assemble` again. No answer, no
  network, or "Not now", and it carries on as before.

**In 1.1:** lessons from the first real teams, each one something a team changed by hand in its
first weeks:

- **Your Chief can merge** after review, if you say so.
- **A lighter process** by default: fewer PRs, fewer review rounds, fewer messages.
- **One permission mode for every chat**, so messages between chats never get stuck.
- **Four new slips to watch for**, learned the hard way.

Full list in the [changelog](CHANGELOG.md).

## FAQ

<details>
<summary><b>Does it use more of my Claude plan?</b></summary>

Each open chat uses your plan, like any chat. Small teams are the default for small projects,
you choose each chat's model on the approval screen, and the default process is light on
purpose.
</details>

<details>
<summary><b>Will it mess with my existing project?</b></summary>

No. It reads the default branch without touching your checkout, never runs your scripts and
never opens secrets. Setup is built in its own copy of the folder and arrives as a pull
request. If your project deploys from main, is public, or belongs to someone else, the notes go
in a separate private repo and nothing is committed to the project.
</details>

<details>
<summary><b>Do I have to click Merge on every pull request?</b></summary>

Only if you want to. In its first session your Chief asks; if you hand merging over, it merges
each PR only after a READY verdict and a check that nothing changed since the review, then tells
you. On a repo whose owners merge, they always do.
</details>

<details>
<summary><b>Can I use it on someone else's repo?</b></summary>

Yes. Your team works on its own branches, its notes stay in your private notes repo, and its
review comments there carry technical findings only. The owners merge by their own process.
</details>

<details>
<summary><b>Terminal or desktop app?</b></summary>

Both. On the desktop app the Chief can start the rest of the team himself. The browser version
of Claude Code isn't supported yet.
</details>

<details>
<summary><b>I set up a team with an older version. How do I get the new one?</b></summary>

From 1.2 on, `/assemble` offers the update itself when you run it. On 1.0 or 1.1, update by
hand once (below). Your team keeps its own rules; tell your Chief which changes you want, and
it updates them by a pull request like any rule change.
</details>

## Requirements

- **Claude Code**, in the terminal or the desktop app
- **git**, and the **GitHub CLI** (`gh`) logged in with `gh auth login`
- A project on **github.com**, or an empty folder (it can create a private repo for you)

## Good to know

- **Not built yet:** setting up a brand-new project that is already live, and adding or
  retiring employees on a team whose notebook lives in a separate repo. It says so and stops.
- **The desktop app route** is newer and less tested than the terminal. Issues and pull
  requests are welcome.
- **Updating:** from 1.2 on, every `/assemble` run checks for a new version and offers to
  update itself (it asks first, and changes only the skill's own folder). By hand in the
  terminal: `git -C ~/.assemble-src pull --ff-only`, then `rm -rf ~/.claude/skills/assemble`,
  then the second install line again.
- **Uninstalling:** delete `~/.claude/skills/assemble`. Your projects keep their `team/` folder.
- Unrelated projects with similar names exist (for example a `team-assemble` plugin, as of
  2026-10-12).

## Licence

- **The skill** is [MIT](LICENSE): use it, change it, share it, keeping the copyright notice.
- **The files it writes into your project** are yours (public domain under CC0 1.0): no
  attribution needed.
- Contributions come in under the same terms: see [CONTRIBUTING.md](CONTRIBUTING.md).

<div align="center">

*Built on Claude Code. The employee method, by Hriday Jain.*

</div>
