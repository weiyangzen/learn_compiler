# Research: sources/llvm-project/llvm/test/MC/ARM/vfp-aliases.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vfp-aliases.s`
Purpose: positive alias canonicalization test for the same VFP aliases, showing they print as `fstmiax`, `fldmiax`, `fstmdbx`, and `fldmdbx`. Important detail is conditional alias normalization (`cs` becomes canonical `hs`). Study note: this is asm-printer normalization, not just acceptance.
