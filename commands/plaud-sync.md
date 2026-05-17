# Plaud Sync — New Only

Pull new Plaud recordings that haven't been imported yet and add them to your Obsidian vault.

> **Setup:** Before first use, open this file and set your vault path in step 2.

## Steps

### 1. Check for new recordings
Run `~/.npm-global/bin/plaud files --page-size 100` (then `--page 2`, `--page 3`, etc. until a page returns 0 results).

If the command fails with an auth error, tell the user to run `~/.npm-global/bin/plaud login` first.

**Skip these recordings entirely:**
- Title matches (case-insensitive): "Welcome to Plaud.ai", "How to use Plaud", or starts with "Try It Out"

### 2. Set your vault path
All transcript files go into: `<YOUR_OBSIDIAN_VAULT>/Transcripts/`
Replace `<YOUR_OBSIDIAN_VAULT>` with the full path to your Obsidian vault, e.g. `/Users/yourname/Documents/My Vault`.

### 3. Find already-imported IDs
```
grep -r "plaud_id:" "<YOUR_OBSIDIAN_VAULT>/Transcripts/" --include="*.md" -rh
```
Build a set of already-imported IDs and skip them.

### 4. For each new recording

**a. Get the transcript:**
```
~/.npm-global/bin/plaud transcript <id>
```

**b. Extract identified speakers** using a line-anchored regex: `^\[\d+:\d+ - \d+:\d+\] ([^:]{1,40}): `
- Remove the recorder's labels: anything matching `^(M|Mo|Maurice|You|Speaker \d+)$` — replace "Maurice" with your own name/initials as Plaud labels you
- Reject names that don't match `^[A-Z][a-zA-Z'\-]+(?:\s[A-Z][a-zA-Z'\-]+)*$` (filters noise/phrases mis-tagged as speakers)

**c. Determine subfolder:**
- 1+ identified speakers → sort alphabetically → join with ` + ` (cap at 80 chars)
- Solo recording (only your labels) → your name (e.g. `Maurice`)
- Multiple unresolved "Speaker N" → `Unidentified`

**d.** Run `~/.npm-global/bin/plaud summary <id>` — strip "- Fetching..." header, "Summary: title" line, and `![PLAUD NOTE](...)` image lines

**e.** Run `~/.npm-global/bin/plaud file <id>` — extract title, created_at (YYYY-MM-DD), duration

**f.** Create subfolder if needed, write file as `YYYY-MM-DD <sanitized-title>.md`:

```markdown
---
title: "{{title}}"
date: {{YYYY-MM-DD}}
plaud_id: {{id}}
duration: {{duration}}
participants:
  - {{your name}}
  - {{identified speakers...}}
tags:
  - transcript
  - plaud
source: plaud
---

## Summary

{{summary}}

---

## Transcript

{{transcript}}
```

### 5. Regenerate `_Index/index.md`
Scan all `.md` files recursively under Transcripts (excluding `index.md`). Extract `title` and `date` from frontmatter — for legacy files without frontmatter, infer date from `- Created: Weekday, Month DD, YYYY` in content or a `YYYY-MM-DD` filename prefix. Sort newest-first, group by `## YYYY — Month` then `### Subfolder`. Write to `Transcripts/_Index/index.md`.

### 6. Report
- Titles of newly added transcripts and which subfolder each landed in
- Confirmation that index.md was updated
- Or: "Already up to date — no new recordings found."
