# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/statistics-fib.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/statistics-fib.s`
Large monolithic DWARF fixture for a normal, non-split program computing Fibonacci values. It includes real code for `real_fib`, `fib`, and `main`, many location lists in `.debug_loc`, abstract/concrete inline relationships, arrays/pointers/base types in `.debug_info`, and ranges in `.debug_ranges`. Integration role is likely statistics or dump-coverage testing over a realistically rich CU. Risks are large surface area and dense offset coupling across strings, loclists, ranges, and inlined-subroutine DIEs.
