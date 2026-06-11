# Research: sources/llvm-project/llvm/test/MC/MachO/cfi-advance-loc-err.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/cfi-advance-loc-err.s`
Purpose: negative test for invalid CFI `advance_loc` generation when non-private labels split a CFI stream. `_bar` is allowed as `.alt_entry`, but `tmp0` and `.tmp1` before subsequent `.cfi_adjust_cfa_offset` directives must trigger errors. Study note: this protects unwind-table structural rules around atom boundaries and label visibility.
