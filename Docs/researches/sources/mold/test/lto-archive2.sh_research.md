# Research: sources/mold/test/lto-archive2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-archive2.sh`
Purpose: smoke test that an archive containing a `-flto=auto` object doesn’t break a link that does not need it. Important symbols/config: archive with empty LTO object, trivial `main`, final link succeeds. Dependencies/integration: archive scanning/unclaimed LTO object handling. Risks/study notes: weak assertion but useful crash regression.
