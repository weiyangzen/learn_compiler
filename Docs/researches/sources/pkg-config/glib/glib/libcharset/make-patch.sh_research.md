# Research: sources/pkg-config/glib/glib/libcharset/make-patch.sh

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/libcharset/make-patch.sh`
Purpose: helper script to regenerate `libcharset-glib.patch` against an external upstream libcharset source tree.

- Important steps: validates one argument and presence of `$ORIGINAL/lib/localcharset.c`; extracts `VERSION` from `configure.ac`; diffs selected upstream files against the local vendored copies and appends unified diffs into `libcharset-glib.patch`.
- Dependencies: `sh`, `grep`, `sed`, `diff`.
- Integration role: documents/automates the maintenance workflow for keeping GLib’s vendored libcharset modifications reviewable as a patch on top of upstream.
- Risks: unquoted shell variables/paths will break on spaces or shell metacharacters; `VERSION` extraction assumes a simple `VERSION=` line shape.
- Study notes: only a curated subset of files is diffed, which implies local changes outside that subset would not be represented in the generated patch.
