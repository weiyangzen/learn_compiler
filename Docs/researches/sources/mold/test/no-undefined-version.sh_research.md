# Research: sources/mold/test/no-undefined-version.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-undefined-version.sh`
Purpose: checks version scripts assigning versions to nonexistent symbols emit diagnostics. Important symbols/config: script wants `foo` under `ver_x`, object has only `main`; linker output must mention symbol not found. Dependencies/integration: version-script validation/error formatting. Risks/study notes: opposite of `--undefined-version` behavior covered elsewhere.
