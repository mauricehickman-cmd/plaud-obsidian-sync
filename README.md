# Plaud → Obsidian Sync via Claude Code

Automatically pull transcripts from your [Plaud](https://plaud.ai) recorder into your [Obsidian](https://obsidian.md) vault using [Claude Code](https://claude.ai/code) slash commands. Transcripts land in speaker-named subfolders with AI summaries and structured frontmatter — ready to search, query, and link from day one.

---

## What You Get

- **4 slash commands** for syncing new, all, from a date, or specific recordings
- **Speaker-based folder routing** — transcripts automatically sorted by who was in the meeting
- **Auto-generated index** — a living table of contents in your vault that updates on every sync
- **Structured frontmatter** — date, participants, duration, and Plaud ID on every file

---

## Prerequisites

| Tool | Install |
|---|---|
| [Plaud recorder + account](https://plaud.ai) | Sign up at plaud.ai |
| [Node.js v20+](https://nodejs.org) | `brew install node` or download from nodejs.org |
| [Claude Code](https://claude.ai/code) | Download from claude.ai/code |
| [Obsidian](https://obsidian.md) | Download from obsidian.md |

---

## Setup

### Step 1 — Install the Plaud CLI

```bash
npm install -g @plaud-ai/cli
```

If you get a permissions error, install to a local prefix instead:

```bash
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
npm install -g @plaud-ai/cli
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

Verify it works:
```bash
plaud --help
```

### Step 2 — Authenticate with Plaud

```bash
plaud login
```

This opens a browser window for OAuth. After authenticating, your token is saved to `~/.plaud/tokens.json`.

Verify:
```bash
plaud me
```

### Step 3 — Create a Transcripts folder in your Obsidian vault

Inside your vault, create a folder called `Transcripts`. Inside that, create a `_Index` subfolder. Example structure:

```
My Vault/
└── Transcripts/
    ├── _Index/
    │   ├── index.md          ← auto-generated TOC
    │   └── syncinstructions.md
    ├── Paul Guthrie/
    ├── Zain/
    ├── Maurice/
    └── Unidentified/
```

### Step 4 — Install the slash commands

Copy the 4 command files into Claude Code's global commands folder:

```bash
mkdir -p ~/.claude/commands
cp commands/*.md ~/.claude/commands/
```

### Step 5 — Configure your vault path

Open each of the 4 files in `~/.claude/commands/` and replace `<YOUR_OBSIDIAN_VAULT>` with the full path to your vault, e.g.:

```
/Users/yourname/Documents/My Vault/Transcripts/
```

Do this in all 4 files. It's a one-time setup.

### Step 6 — Run your first sync

Open Claude Code (terminal or desktop app) and type:

```
/plaud-sync
```

Claude will pull your recent recordings, sort them into speaker folders, and create your index. The first run may take a few minutes depending on how many recordings you have.

---

## Commands

| Command | What it does |
|---|---|
| `/plaud-sync` | Pull only new recordings not yet in the vault |
| `/plaud-sync-all` | Wipe everything and reimport clean from Plaud |
| `/plaud-sync-from 2026-05-01` | Sync from a specific date forward |
| `/plaud-sync-ids abc123 def456` | Re-import specific recordings by Plaud ID |

---

## How Folders Are Named

Recordings are routed into subfolders based on identified speakers in the transcript:

| Situation | Subfolder |
|---|---|
| One identified speaker | `Speaker Name/` |
| Multiple identified speakers | `Name A + Name B/` |
| Solo — only you speaking | `YourName/` |
| Others not identified by Plaud | `Unidentified/` |

**Tip:** Plaud identifies speakers better when you label them in the app during or after a recording. The more you name people, the cleaner your folder routing will be.

---

## Transcript Format

Every imported transcript is a Markdown file with this structure:

```markdown
---
title: "Meeting Title"
date: 2026-05-17
plaud_id: abc123def456
duration: 47m12s
participants:
  - Maurice
  - Paul Guthrie
tags:
  - transcript
  - plaud
source: plaud
---

## Summary

AI-generated summary from Plaud...

---

## Transcript

[00:00 - 00:30] Maurice: Hey, how's it going?
[00:31 - 01:00] Paul Guthrie: Good, just got back from...
```

---

## Tips

- Run `/plaud-sync` after a day of meetings to stay current
- Run `/plaud-sync-all` after reorganizing things in the Plaud app
- The `plaud_id:` frontmatter field is how the sync tracks what's already been imported — don't remove it
- Onboarding recordings ("Welcome to Plaud.ai", "How to use Plaud", "Try It Out") are automatically skipped

---

## License

MIT — use freely, modify as needed.
