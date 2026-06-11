# Research: sources/mold/test/undefined.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/undefined.sh`
Purpose: tests `-u/--undefined` root extraction on a freestanding static link. Important symbols/config: archive has `foo` and `bar`; bare link includes neither, `-u foo` pulls only `foo`, adding `--undefined=bar` pulls both. Dependencies/integration: classic undefined-root behavior. Risks/study notes: direct mold invocation avoids CRT noise.
