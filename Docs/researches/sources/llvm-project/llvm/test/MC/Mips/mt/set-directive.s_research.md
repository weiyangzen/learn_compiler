# Research: sources/llvm-project/llvm/test/MC/Mips/mt/set-directive.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mt/set-directive.s`
- Purpose/coverage: verifies `.set mt` is printed in assembly output but does not set the MT ASE bit in `.MIPS.abiflags`.
- Notes: The distinction between `.set mt` and `.module mt` is the whole point. This is valuable when debugging why extension state appears accepted during assembly but does not propagate to ABI metadata.
