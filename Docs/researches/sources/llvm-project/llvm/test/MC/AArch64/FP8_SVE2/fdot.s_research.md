# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fdot.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fdot.s`
Positive encoding coverage for FP8 `fdot` in both dot2 (`z?.h`) and dot4 (`z?.s`) families, each with indexed-lane and whole-group forms plus `movprfx` compatibility examples. Important configuration splits architectural spelling (`ssve-fp8dot*`) from objdump spelling (`sve2,+fp8dot*`), which is useful when tracing feature aliases. Integration role is assembler/disassembler coverage for both opcode families; risk is feature-name mismatch or indexed/group opcode swaps.
