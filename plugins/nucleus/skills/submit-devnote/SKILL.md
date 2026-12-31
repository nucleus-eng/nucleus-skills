---
name: submit-devnote
description: Open a draft pull request that adds a new DevNote directory to nucleus-devnote-archive-1. Use when a DevNote's main.md, curvenote.yml and assets are ready for review, whichever skill or person wrote them. Produces a branch and a draft PR with a reviewer checklist, never a merge. For a DevNote already published on the Curvenote venue, use migrate-devnote instead.
---

# Submit a DevNote

Every new DevNote goes to `nucleus-eng/nucleus-devnote-archive-1`, whether it
came from a DevStudio log, a collaborator's document or a person's own draft.
In the DevStudio pipeline, `devstudio-assemble-devnote-assets` hands off to
this skill once every asset is in place.

## Provenance

Replaces `devstudio-submit-to-github`, which targeted
`nucleus-eng/devstudio-board`. Those DevNotes have moved to the archive.
Not yet run end to end against the archive.

## Prerequisites

Before running, confirm:
```bash
gh auth status
git -C ~/src/nucleus-eng/nucleus-devnote-archive-1 log --oneline -1
```

If the repo isn't cloned locally:
```bash
git clone --depth 1 https://github.com/nucleus-eng/nucleus-devnote-archive-1.git \
  ~/src/nucleus-eng/nucleus-devnote-archive-1
```

The archive is large, so clone it with `--depth 1` and allow time.

If `gh auth` fails, stop and ask the user to authenticate before proceeding —
don't attempt to work around missing credentials.

## Step 1 — pull latest main

Always start from a fresh main to avoid branch conflicts:
```bash
cd ~/src/nucleus-eng/nucleus-devnote-archive-1
git checkout main
git pull origin main
```

## Step 2 — create a branch

Branch naming convention: `devnote/<devnote-slug>` where slug matches the
directory name that will be created under `devnotes/` — e.g.
`devnote/2026-garenne-pH-sensor`.

```bash
git checkout -b devnote/<devnote-slug>
```

Never reuse an existing branch — if one already exists for this slug, stop and
ask the user whether to delete and recreate, or work from the existing branch.

## Step 3 — copy the DevNote directory

Copy the complete DevNote directory into `devnotes/<devnote-slug>/`:

```bash
cp -r /path/to/produced-devnote/ \
  ~/src/nucleus-eng/nucleus-devnote-archive-1/devnotes/<devnote-slug>/
```

Verify the expected structure is present before committing:
```bash
ls ~/src/nucleus-eng/nucleus-devnote-archive-1/devnotes/<devnote-slug>/
# Expected: main.md, curvenote.yml, and whichever of experiments/,
#           figures/, dna/ and general/ the DevNote uses
```

Flag and stop if `main.md` or `curvenote.yml` are missing — these are the
minimum required for the GitHub Action to run successfully.

## Step 4 — commit

```bash
cd ~/src/nucleus-eng/nucleus-devnote-archive-1
git add devnotes/<devnote-slug>/
git commit -m "Add DevNote: <title> (<devnote-slug>)

Source: <the log, document or draft it was written from>
REVIEW items remaining: <count> (see main.md for details).
Reviewer: <name>"
```

List the REVIEW item count in the commit message so the reviewer knows
at a glance whether this is clean or needs attention before merging.

## Step 5 — push and open a draft PR

```bash
git push origin devnote/<devnote-slug>
gh pr create \
  --repo nucleus-eng/nucleus-devnote-archive-1 \
  --base main \
  --head devnote/<devnote-slug> \
  --title "DevNote: <title>" \
  --body "$(cat << 'EOF'
## DevNote submission

**Slug**: <devnote-slug>
**Author(s)**: <author names from curvenote.yml>
**Date**: <date from curvenote.yml>

### REVIEW items remaining
<list any open REVIEW flags from main.md and curvenote.yml>

### Asset chain status
<list any figures with asset_chain_complete: false from manifest>

### Checklist for the reviewer before merging
- [ ] All REVIEW flags resolved in main.md and curvenote.yml
- [ ] Corresponding author email and ORCID present in curvenote.yml
- [ ] Keywords added (currently commented out — generate from content)
- [ ] curvenote check bnext-devnotes passes all required checks
- [ ] Notebook(s) in toc are independently runnable or removed
- [ ] thumbnail set to a figure with a solid background

EOF
)" \
  --draft
```

Always open as a **draft PR** — never open as ready-for-review, and never merge.
The reviewer decides when it's ready to merge.

## Step 6 — run venue checks (optional but recommended)

If the Curvenote CLI is available in the session:
```bash
cd ~/src/nucleus-eng/nucleus-devnote-archive-1/devnotes/<devnote-slug>
curvenote check bnext-devnotes
```

Paste the check output into the PR as a comment. The messages known to be
harmless are listed in
[`migrate-devnote/references/verify-submit.md`](../migrate-devnote/references/verify-submit.md)
§ 7. Link 403 errors from NEB and Greiner are harmless too.

If `curvenote` isn't available, note this in the PR description so the reviewer knows
to run it manually before merging.

## What this skill does not do

- Does not merge the PR — always a human action
- Does not push to `main` directly — branch + draft PR only
- Does not run the GitHub Action — fires automatically on merge to `main`
- Does not generate keywords — still flagged as REVIEW in `curvenote.yml`
- Does not decide the license. CC-BY-4.0 is the default; CERN-OHL-P is a person's decision
