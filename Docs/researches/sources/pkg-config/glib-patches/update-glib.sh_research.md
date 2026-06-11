# Research: sources/pkg-config/glib-patches/update-glib.sh

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/glib-patches/update-glib.sh`
Purpose: maintenance script for refreshing the bundled GLib snapshot from a local Git checkout; important symbols are `tag=2.38.2`, optional `--commit`, aggressive pruning of directories/files, and patch application from `glib-patches/patchlist`. Dependencies: `git`, `patch`, `tar`, local repo checkout, and patch files; integration role is vendor-update automation for the internal GLib copy. Risks/study notes: destructive `rm -rf glib` behavior is intentional, and the script assumes the upstream tree layout matches the pruning rules.
