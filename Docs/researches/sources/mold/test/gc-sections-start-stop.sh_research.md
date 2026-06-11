# Research: sources/mold/test/gc-sections-start-stop.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gc-sections-start-stop.sh`
Purpose: tests GC of named data sections alongside synthetic `__start_/__stop_` symbols. Important symbols/config: `dead_data` in section `foo`, `live_data` in `bar`, main references `__start_bar`/`__stop_bar`; GC should retain only `bar`-related pieces. Dependencies/integration: validates marker symbols keep only the referenced section family alive. Risks/study notes: section names that are valid C identifiers get special synthetic symbols.
