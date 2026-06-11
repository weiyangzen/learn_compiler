# Research: sources/llvm-project/llvm/test/MC/Mips/mt/module-directive.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/module-directive.s`
- Purpose/coverage: checks that `.module mt` sets the MT ASE bit in `.MIPS.abiflags` and is re-emitted in assembly output.
- Notes: This file contrasts with `mt/set-directive.s`, which does not set the ABI flag. Integration role: confirms `.module` changes object metadata, not just textual state.
