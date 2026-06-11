# Research: sources/mold/test/library.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/library.sh`
Purpose: tests `--library` option spelling with space and `=` forms. Important symbols/config: shared `libfoobar.so`, executable linked via `-Wl,--library,foobar` and `--library=foobar`, with rpath. Dependencies/integration: alternative driver interface for `-l`. Risks/study notes: purely argument-parsing/lookup behavior.
