# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-types.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-types.s`
Purpose: stress test for frame-variable size/location recovery across many C++ type wrappers on i386. Important symbols are locals `a` through `m`, with DWARF covering base types, pointers, references, rvalue references, pointer-to-member, const/volatile/restrict wrappers, typedefs, arrays, and a user-defined/template-related type; the file also uses DWARF5 forms like `strx1` and `addrx`. Dependencies are x86 `llvm-mc`, DWARF5 parsing, and `FRAME` output formatting. Integration role is validating that symbolizer strips type wrappers and computes correct byte sizes/offsets; risk is that changes in DWARF5 form handling or wrapper unwrapping will shift many expected rows.
