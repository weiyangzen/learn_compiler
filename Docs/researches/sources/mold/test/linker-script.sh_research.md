# Research: sources/mold/test/linker-script.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/linker-script.sh`
Purpose: basic `GROUP(...)` linker script acceptance in three forms: positional input, `-T`, and `--script`. Important symbols/config: script wraps one object with `main`; all linked executables run. Dependencies/integration: baseline linker-script entry points. Risks/study notes: shows mold treats simple group scripts both as input and as controlling script.
