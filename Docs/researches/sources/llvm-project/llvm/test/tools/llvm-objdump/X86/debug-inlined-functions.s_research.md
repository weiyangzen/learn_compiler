# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/debug-inlined-functions.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/debug-inlined-functions.s`
Purpose: comprehensive test for `--debug-inlined-funcs` on x86_64, including unicode/ascii modes, demangling, `limits-only`, custom indent, and combined `--debug-vars`. Important symbols are mangled `_Z3barii`, `_Z3fooii`, the inlined-subroutine DWARF5 tree, and loclists using entry-value expressions. Integration role is the main golden test for inline-stack rendering in objdump; risk is very high because both DWARF structure and output columns are pinned.
