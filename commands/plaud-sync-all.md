# Plaud Sync — Complete Resync

Wipe all previously imported Plaud transcripts and reimport everything from scratch. Use this after reorganizing recordings or folders in the Plaud app.

> **Setup:** Before first use, set `<YOUR_OBSIDIAN_VAULT>` to your vault path throughout this file.

## Steps

### 1. Delete all previously imported transcripts
Find all `.md` files under `<YOUR_OBSIDIAN_VAULT>/Transcripts/` that contain `plaud_id:` in frontmatter, delete them, then delete any subfolders that are now empty (do NOT delete the root Transcripts folder or `_Index/`).

### 2. Fetch all recordings from Plaud
Run `~/.npm-global/bin/plaud files --page-size 100` (paginate until a page returns 0 results).

**Skip these recordings entirely:**
- Title matches (case-insensitive): "Welcome to Plaud.ai", "How to use Plaud", or starts with "Try It Out"

### 3. Import each recording
For each ID follow the same import logic as `/plaud-sync` steps 4a–4f:
- Get transcript → extract speakers → determine subfolder
- Get summary and metadata
- Create subfolder if needed
- Write `YYYY-MM-DD <sanitized-title>.md` with the standard frontmatter template

### 4. Regenerate `_Index/index.md`
Same as `/plaud-sync` step 5.

### 5. Report
- Total recordings imported
- List of subfolders created
- Confirmation that index.md was updated
