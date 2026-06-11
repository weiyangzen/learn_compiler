# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-compact-unwind-fallback.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-compact-unwind-fallback.s`
- Purpose: regression test that unsupported/odd CFI patterns fall back to DWARF unwind instead of asserting during compact-unwind generation.
- Important symbols/configuration: Mach-O iOS object generation; functions `_cfi_dwarf0`..`_cfi_dwarf3` use `.cfi_startproc/.cfi_endproc`, noncanonical CFA definitions, repeated `.cfi_def_cfa*`, and offsets.
- Dependencies/integration role: exercises interaction between MC CFI parsing, compact unwind encoder, and DWARF FDE emission.
- Risks: checks only fallback behavior (`0x03000000`) and one visible DWARF CFA detail, not semantic unwind correctness beyond that.
- Study notes: useful if modifying compact-unwind eligibility rules; each function models a different reason compact encoding should be rejected.
