# Research: sources/mold/test/stdout.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/stdout.sh`
Purpose: verifies linker can write output binary to stdout. Important symbols/config: `$CC ... -o - > $t/exe`, then chmod/run; build-id enabled. Dependencies/integration: stream-output path. Risks/study notes: relevant for tool pipelines and wrappers.
