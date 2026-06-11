# Research: sources/mold/test/gnu-warning.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/gnu-warning.sh`
Purpose: ensures `.gnu.warning.*` input sections are not copied into output while normal code still works. Important symbols/config: warning strings for `foo`/`bar`, `main` prints “Hello world”. Dependencies/integration: section filtering behavior. Risks/study notes: no symbol actually references the warnings; this is about avoiding spurious output sections.
