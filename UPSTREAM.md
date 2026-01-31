# Syncing with Upstream (OpenWork)

This document explains how to pull updates from the original OpenWork repository.

## Setup (One Time)

```bash
# Add upstream remote
git remote add upstream https://github.com/different-ai/openwork.git

# Verify
git remote -v
# origin    https://github.com/berkozero/OpenWand.git (fetch)
# origin    https://github.com/berkozero/OpenWand.git (push)
# upstream  https://github.com/different-ai/openwork.git (fetch)
# upstream  https://github.com/different-ai/openwork.git (push)
```

## Fetching Upstream Changes

```bash
# Fetch latest from upstream (doesn't merge anything)
git fetch upstream

# See what's new
git log HEAD..upstream/dev --oneline
```

## Merging Upstream Updates

When you want to pull in upstream fixes:

```bash
# Make sure you're on your main branch
git checkout dev

# Merge upstream changes
git merge upstream/dev

# Resolve any conflicts, then push
git push origin dev
```

## Cherry-Picking Specific Fixes

If you only want specific commits (e.g., a security fix):

```bash
# Find the commit hash
git log upstream/dev --oneline

# Cherry-pick just that commit
git cherry-pick <commit-hash>
```

## When to Sync

Consider syncing when:
- Security vulnerabilities are fixed upstream
- Critical bugs are resolved
- New OpenCode SDK versions are adopted

Avoid syncing:
- UI changes that conflict with Muggle philosophy
- Features that expose technical complexity
