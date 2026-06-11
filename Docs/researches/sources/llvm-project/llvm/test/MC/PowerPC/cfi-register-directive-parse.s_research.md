# Research: sources/llvm-project/llvm/test/MC/PowerPC/cfi-register-directive-parse.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/cfi-register-directive-parse.s`
Tests that `.cfi_register` accepts registers with `%` prefixes in operand syntax, matching ordinary instruction parsing. Important symbols are `lr` and `%r12`; integration role is in the assembler’s CFI directive parser rather than backend codegen.
