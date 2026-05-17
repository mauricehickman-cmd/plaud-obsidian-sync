# How to Sync Your Plaud Transcripts into Obsidian Using Claude Code

**A step-by-step walkthrough — terminal included**

---

## What This Guide Covers

By the end of this guide you will have:

- Your Plaud transcripts automatically pulled into Obsidian as structured Markdown files
- Recordings organized into speaker-named folders
- An auto-updating table of contents in your vault
- Four slash commands you can run anytime to stay in sync

**Time to complete:** ~15 minutes

---

## What You Need

Before starting, make sure you have:

1. **A Plaud account** — sign up at plaud.ai
2. **Node.js v20 or higher** — check with `node --version` in your terminal
3. **Claude Code** — download at claude.ai/code
4. **Obsidian** — download at obsidian.md with an existing vault set up

---

## Part 1 — Install the Plaud CLI

The Plaud CLI lets you access your recordings from the terminal. It's what Claude Code uses under the hood to pull your transcripts.

Open your terminal and run:

```bash
npm install -g @plaud-ai/cli
```

If you see a permissions error (`EACCES`), install to a local folder instead:

```bash
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
npm install -g @plaud-ai/cli
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

Verify the install worked:

```bash
plaud --help
```

You should see a list of available commands.

---

## Part 2 — Log In to Plaud

```bash
plaud login
```

This opens a browser window where you authorize the CLI with your Plaud account. Once authorized, your token is saved automatically.

Confirm it worked:

```bash
plaud me
```

You should see your name and email.

---

## Part 3 — Set Up Your Obsidian Vault

Inside your Obsidian vault, create a `Transcripts` folder. Inside that, create a `_Index` subfolder. You can do this in Obsidian's file explorer or in Finder.

Your structure should look like:

```
My Vault/
└── Transcripts/
    └── _Index/
```

The sync commands will create all the speaker subfolders automatically on first run.

---

## Part 4 — Install the Claude Code Slash Commands

Download or clone this repo, then copy the command files into Claude Code's global commands folder:

```bash
mkdir -p ~/.claude/commands
cp commands/*.md ~/.claude/commands/
```

This installs four slash commands:
- `/plaud-sync` — sync new recordings only
- `/plaud-sync-all` — full resync from scratch
- `/plaud-sync-from` — sync from a specific date
- `/plaud-sync-ids` — re-import specific recordings by ID

---

## Part 5 — Configure Your Vault Path

Open each of the four files you just copied into `~/.claude/commands/` and replace `<YOUR_OBSIDIAN_VAULT>` with the full path to your Transcripts folder.

For example, if your vault is at `/Users/yourname/Documents/My Vault`, replace:

```
<YOUR_OBSIDIAN_VAULT>/Transcripts/
```

with:

```
/Users/yourname/Documents/My Vault/Transcripts/
```

Do this in all four command files. It only takes a minute and is a one-time setup.

---

## Part 6 — Run Your First Sync

Open Claude Code (the terminal app, desktop app, or VS Code extension) and type:

```
/plaud-sync
```

Claude will:
1. Pull your recent recordings from Plaud
2. Extract the transcript and AI summary for each one
3. Identify speakers and sort recordings into named subfolders
4. Create a structured Markdown file for each transcript
5. Generate an `index.md` table of contents in your `_Index` folder

The first run takes a few minutes depending on how many recordings you have. Subsequent syncs are fast since already-imported recordings are skipped.

---

## Part 7 — What Your Vault Looks Like After

After the first sync your Transcripts folder will look something like this:

```
Transcripts/
├── _Index/
│   ├── index.md              ← auto-generated TOC, updated on every sync
│   └── syncinstructions.md   ← this guide, for reference
├── Paul Guthrie/
│   └── 2026-05-17 Strategic Outreach Planning.md
├── Zain/
│   └── 2026-05-12 AIQ Assessment MVP.md
├── Maurice/
│   └── 2026-05-13 Articulation for Anna.md
└── Unidentified/
    └── 2026-05-08 Josh Discussion.md
```

Each transcript file looks like this:

```markdown
---
title: "Strategic Outreach Planning for Conference"
date: 2026-05-17
plaud_id: 5b1734f299...
duration: 40m38s
participants:
  - Maurice
  - Paul Guthrie
tags:
  - transcript
  - plaud
source: plaud
---

## Summary

AI-generated summary of the meeting...

---

## Transcript

[00:00 - 00:30] Maurice: Hey, how's it going?
[00:31 - 01:00] Paul Guthrie: Good, just wrapped up...
```

---

## Using the Commands Day-to-Day

**After a day of meetings — pull what's new:**
```
/plaud-sync
```

**After reorganizing things in the Plaud app — start fresh:**
```
/plaud-sync-all
```

**Catch up from a specific date:**
```
/plaud-sync-from 2026-05-01
```

**Re-import a specific recording (e.g. to fix its folder):**
```
/plaud-sync-ids abc123def456
```

Find a recording's ID from the `plaud_id:` field in its frontmatter, or by running:
```bash
plaud search "meeting title keyword"
```

---

## How Speaker Folders Work

Claude reads the transcript and extracts speaker names that Plaud identified:

| Situation | Where the file goes |
|---|---|
| One identified other speaker | `Speaker Name/` |
| Multiple identified speakers | `Name A + Name B/` |
| Only you speaking | `YourName/` |
| Others not identified | `Unidentified/` |

**Pro tip:** Plaud identifies speakers better when you label them in the app during or after recording. The more consistently you name people, the cleaner your vault organization will be.

---

## Troubleshooting

**`plaud: command not found`**
Your PATH isn't updated yet. Run `source ~/.bash_profile` or open a new terminal window.

**`Authentication required` error in Claude Code**
Run `plaud login` in your terminal and re-authenticate.

**Transcripts landing in `Unidentified/`**
Plaud didn't tag the other speakers by name. Open the recording in the Plaud app, label the speakers, then run `/plaud-sync-ids <id>` to re-import that recording with the updated names.

**Already-imported transcripts not updating**
Use `/plaud-sync-ids <id>` to force a re-import of specific recordings, or `/plaud-sync-all` to wipe and redo everything.

---

*Built with Claude Code · Plaud CLI · Obsidian*
