# Research: sources/llvm-project/llvm/test/MC/Mips/module-directive-bad.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/module-directive-bad.s`
- Purpose/coverage: exhaustive negative matrix proving `.module` must appear before any code-like or state-mutating directive, across many `.set` variants, ISA switches, ASE toggles, and PIC setup directives.
- Notes: The internal `.llvm_internal_mips_reallow_module_directive` escape hatch is the key configuration symbol here; the file repeatedly uses it to verify the restriction can be reset intentionally. Risk is maintenance cost: any new directive considered “code” may need to be added to this matrix.
