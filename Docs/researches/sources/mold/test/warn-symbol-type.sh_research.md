# Research: sources/mold/test/warn-symbol-type.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/warn-symbol-type.sh`
Purpose: verifies linker warns on symbol type mismatch against libc-provided names. Important symbols/config: data symbol `times` collides with libc function `times`; shared link must emit `warning: symbol type mismatch: times`. Dependencies/integration: ABI sanity diagnostics. Risks/study notes: practical collision example.
