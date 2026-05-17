# Plaud Sync — Specific IDs

Re-import one or more Plaud recordings by ID. Deletes the existing vault file and rewrites fresh. Use this to fix routing or refresh a specific transcript's content.

Usage: `/plaud-sync-ids <id1> <id2> ...`
Example: `/plaud-sync-ids abc123 def456`

Find a recording's ID via `~/.npm-global/bin/plaud search <keyword>` or from the `plaud_id:` field in any transcript's frontmatter.

> **Setup:** Set `<YOUR_OBSIDIAN_VAULT>` to your vault path before first use.

## Steps

### 1. Parse the ID list
Split `$ARGUMENTS` on whitespace. If empty, ask: "Which Plaud recording ID(s) should I re-import?"

### 2. For each ID

**a. Find and delete the existing file (if any):**
```
grep -rl "plaud_id: <id>" "<YOUR_OBSIDIAN_VAULT>/Transcripts/" --include="*.md"
```
Delete the file. If its parent subfolder becomes empty, delete the subfolder too.

**b. Re-import from Plaud:**
Follow the same import logic as `/plaud-sync` steps 4a–4f.

### 3. Regenerate `_Index/index.md`
Same as `/plaud-sync` step 5.

### 4. Report
For each ID: old file path (if deleted) → new file path and subfolder.
