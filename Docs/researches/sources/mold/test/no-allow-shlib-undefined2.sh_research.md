# Research: sources/mold/test/no-allow-shlib-undefined2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined2.sh`
Purpose: checks `--no-allow-shlib-undefined` responds to actual provider contents, not stale link metadata. Important symbols/config: after building working setup, `libfoo.so` is replaced by an empty DSO; linking against `-lfoo -lbar` must fail. Dependencies/integration: validation must inspect current DSO definitions. Risks/study notes: catches bugs where DT_NEEDED alone is treated as sufficient.
