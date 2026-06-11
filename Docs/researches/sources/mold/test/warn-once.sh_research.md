# Research: sources/mold/test/warn-once.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/warn-once.sh`
Purpose: checks `--warn-once` deduplicates repeated unresolved-symbol warnings. Important symbols/config: two PIC objects both reference undefined `foo`; log under `--warn-unresolved-symbols,--warn-once` must contain exactly one matching line. Dependencies/integration: diagnostic deduplication feature. Risks/study notes: useful for large links with noisy missing symbols.
