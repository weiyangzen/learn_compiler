# Research: sources/llvm-project/llvm/test/MC/AArch64/prfum.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/prfum.s`
Purpose: verifies `prfm` falls back to unscaled `prfum` for negative or unaligned offsets, while aligned scaled offsets remain `prfm`.
Important symbols/configuration: multiple RUN lines cover direct assembly, objdump round-trip, and re-encode-after-disassemble flow.
Dependencies/integration: hits parser alias selection, instruction printer canonicalization, and encoding differences between unscaled/scaled prefetch forms.
Risks/study notes: the boundary cases are the real value here: `-256`, `-1`, `#1`, `#255`, `#256`.
