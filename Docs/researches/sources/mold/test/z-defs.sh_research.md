# Research: sources/mold/test/z-defs.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-defs.sh`
Purpose: tests `-z defs`/`-no-undefined` enforcement for shared objects, and interaction with `--warn-unresolved-symbols`. Important symbols/config: DSO `a.o` defines `bar()` calling undefined `foo`; default and `-z undefs` succeed, `-z defs` and `-no-undefined` fail, warning mode under `-z defs` emits warning text. Dependencies/integration: core shared-link unresolved policy. Risks/study notes: one of the primary DSO policy tests.
