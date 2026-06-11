# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/statistics-fib.split-dwarf.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/statistics-fib.split-dwarf.s`
Split-DWARF version of the Fibonacci statistics fixture, with both skeleton-side and DWO-side content in one source. Skeleton sections define top-level compile units, ranges base, addr base, and public names/types; DWO sections carry detailed DIEs, loclists, string tables, addr table, and GNU pubnames/pubtypes. Integration role is broad coverage of split-DWARF dumping/statistics paths, especially address-indexed loclists and inlined-subroutine ranges. Risk is very high because the test spans nearly every split-DWARF mechanism simultaneously.
