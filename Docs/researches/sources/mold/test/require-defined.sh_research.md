# Research: sources/mold/test/require-defined.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/require-defined.sh`
Purpose: verifies `-require-defined` forces archive extraction or errors if symbol is absent. Important symbols/config: archive contains `foobar`; without option it stays out, with option it appears in symtab, and requiring `xyz` fails. Dependencies/integration: command-line root-set control. Risks/study notes: similar in spirit to `-u/--undefined` but with stricter validation.
