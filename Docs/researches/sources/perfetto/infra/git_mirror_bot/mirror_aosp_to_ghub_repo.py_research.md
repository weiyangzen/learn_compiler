# Research: sources/perfetto/infra/git_mirror_bot/mirror_aosp_to_ghub_repo.py

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/git_mirror_bot/mirror_aosp_to_ghub_repo.py`
Purpose: long-running bot syncing selected upstream AOSP Perfetto refs into GitHub.

- Uses a bare repo in `WORKDIR`, with remotes:
  - `upstream`: AOSP Gitiles
  - `mirror`: GitHub SSH remote
- `Setup()` initializes the bare repo, configures upstream fetch rules for heads and tags, and adds mirror remote.
- `Sync()` fetches all remotes, filters allowed refs with `FILT_REGEX` (`main`, `master`, `releases/*`, version tags), computes deleted and updated refs, applies them via `git update-ref --stdin`, and optionally force-pushes `--all --prune --follow-tags`.
- `Main()` loops forever with a 60-second polling period.
- Integration role: one-way mirror preserving branch/tag deletions and updates from upstream into GitHub.
- Risks/study notes: script is Python 2 oriented (`#!/usr/bin/env python`, `future_heads.iteritems()`); force-push is intentional; filtering means only a subset of refs is mirrored, and old CL-ref mirroring was explicitly removed.
