# Research: sources/mold/test/warn-unresolved-symbols.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/warn-unresolved-symbols.sh`
Purpose: tests warning-only unresolved-symbol behavior and precedence with `--error-unresolved-symbols`. Important symbols/config: undefined `foo`; default link errors, `-warn-unresolved-symbols` prints warning, adding `--error-unresolved-symbols` suppresses the warning expectation because it becomes fatal. Dependencies/integration: unresolved diagnostic policy. Risks/study notes: complements the richer `unresolved-symbols.sh`.
