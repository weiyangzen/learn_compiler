# Research: sources/mold/test/start-stop-symbol.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/start-stop-symbol.sh`
Purpose: validates synthetic `__start_foo`/`__stop_foo` symbols for archive-contained sections, with and without GC. Important symbols/config: archive member defines `data` in section `foo`; main prints slice `[__start_foo,__stop_foo)` and `data`, both should be “section foo”. Dependencies/integration: start/stop symbol synthesis plus archive extraction and GC roots. Risks/study notes: practical example of section-range iteration.
