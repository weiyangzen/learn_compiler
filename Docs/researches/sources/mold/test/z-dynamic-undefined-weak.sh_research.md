# Research: sources/mold/test/z-dynamic-undefined-weak.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-dynamic-undefined-weak.sh`
Purpose: tests how `-z dynamic-undefined-weak` and `-z nodynamic-undefined-weak` affect a DSO’s ability to bind weak undefined refs at runtime. Important symbols/config: `bar()` weakly references `foo`; when linked against executable defining `foo`, outputs should be `1` for default/dynamic modes and `0` for nodynamic. Dependencies/integration: runtime consequence of exporting weak undef dynsyms. Risks/study notes: concise, behaviorally rich test.
