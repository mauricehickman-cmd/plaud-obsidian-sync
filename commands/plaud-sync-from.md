# Plaud Sync — From Date

Sync all Plaud recordings from a specific date to today. Only imports recordings not already in the vault.

Usage: `/plaud-sync-from YYYY-MM-DD`
Example: `/plaud-sync-from 2026-05-01`

> **Setup:** Set `<YOUR_OBSIDIAN_VAULT>` to your vault path before first use.

## Steps

### 1. Parse the date argument
Read `$ARGUMENTS` for a `YYYY-MM-DD` date. If missing or malformed, ask: "What date should I sync from? (format: YYYY-MM-DD)"

### 2. Fetch recordings from that date
Calculate N = days from the given date to today. Run:
```
~/.npm-global/bin/plaud recent --days <N>
```
Paginate until a page returns 0 results. Filter to IDs with `DATE >= given date`.

**Skip these recordings entirely:**
- Title matches (case-insensitive): "Welcome to Plaud.ai", "How to use Plaud", or starts with "Try It Out"

### 3. Find already-imported IDs
```
grep -r "plaud_id:" "<YOUR_OBSIDIAN_VAULT>/Transcripts/" --include="*.md" -rh
```
Skip any IDs already present.

### 4. Import each new recording
Follow the same import logic as `/plaud-sync` steps 4a–4f.

### 5. Regenerate `_Index/index.md`
Same as `/plaud-sync` step 5.

### 6. Report
- Date range synced
- How many new recordings were imported
- "Already up to date from [date]" if nothing was new
