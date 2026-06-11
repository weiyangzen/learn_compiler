# Research: sources/mold/test/duplicate-error.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/duplicate-error.sh`
Purpose: direct mold regression for duplicate `main` from the same object passed twice. Important symbols/config: assembler object exports `main`; error text must mention both object references. Dependencies/integration: exercises raw linker diagnostic formatting. Risks/study notes: file-origin reporting matters for usability.
