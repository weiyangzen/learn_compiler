# Research: sources/mold/test/no-allow-shlib-undefined.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined.sh`
Purpose: baseline `--no-allow-shlib-undefined` behavior. Important symbols/config: with both `libfoo` and `libbar`, link succeeds; with only `libbar`, link fails on undefined `foo`. Dependencies/integration: direct policy regression. Risks/study notes: simplest form of the more complex variants.
