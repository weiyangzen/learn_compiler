# Research: sources/mold/test/sysroot.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/sysroot.sh`
Purpose: validates `--sysroot` with `-L=...`, absolute `-L/...`, and `$SYSROOT` substitutions, and that relative non-sysrooted paths fail. Important symbols/config: archive under `$t/foo/bar/libfoo.a`, several successful and failing link forms. Dependencies/integration: search-path rewriting logic. Risks/study notes: good compact reference for supported sysroot syntaxes.
