# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rw-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rw-diagnostics.s`
Purpose: negative coverage for zero-extending replicated word loads `ld1rw`. Important checks enforce multiples-of-4 offsets in `[0,252]`, allow only `.s/.d` destinations, restrict predicates, and forbid MOVPRFX-following use. Integration role: validator for the unsigned 32-bit replicated load family. Risks/study notes: compare with `ld1rsw-diagnostics.s` to see the signed/unsigned destination-width differences.
