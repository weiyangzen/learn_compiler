# Research: sources/mold/test/no-allow-shlib-undefined-lto.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined-lto.sh`
Purpose: regression that LTO internalization does not cause false `--no-allow-shlib-undefined` failures when another DSO really provides the symbol. Important symbols/config: hidden `foo` in LTO object, `libbar.so` calls `foo`, `libfoo.so` defines it; link should succeed. Dependencies/integration: import/export recomputation after LTO. Risks/study notes: comments document the prevailing-def/internalization sequence being guarded.
