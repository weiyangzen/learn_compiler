# Research: sources/mold/test/no-warnings.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-warnings.sh`
Purpose: tests warning suppression precedence relative to `-warn-common` and `-fatal-warnings`. Important symbols/config: duplicate common `foo`; `-w` and `--no-warnings` suppress warning text, and `-w` also cancels fatal warnings. Dependencies/integration: warning-policy compatibility with lld/GNU ld expectations. Risks/study notes: explicitly notes lld parity.
