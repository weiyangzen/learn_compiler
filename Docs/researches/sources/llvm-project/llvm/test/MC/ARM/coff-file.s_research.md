# Research: sources/llvm-project/llvm/test/MC/ARM/coff-file.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/coff-file.s`
- Purpose: COFF object test for `.file` symbol emission and auxiliary filename records on Thumb Windows.
- Important symbols/config: `thumbv7-windows`; emits three `.file` directives with varying lengths; checked via `llvm-objdump -t` and `llvm-readobj --symbols`.
- Dependencies/integration: targets COFF backend symbol-table layout, especially `IMAGE_SYM_DEBUG` file records and multi-aux handling.
- Risks/study notes: filenames crossing the 18-byte aux-entry boundary are the main coverage point; useful for backend writers touching COFF symbol serialization.
