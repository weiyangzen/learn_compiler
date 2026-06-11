# Research: sources/mold/test/duplicate-error-lto.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/duplicate-error-lto.sh`
Purpose: same duplicate-symbol regression for LTO objects. Important symbols/config: one `foo` LTO object passed twice; link with `-flto` must still error. Dependencies/integration: plugin path coverage for duplicate detection. Risks/study notes: LTO can delay materialization, so this guards early/late conflict handling.
