# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlal.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlal.s`
Positive tests for `fmlalb` and `fmlalt` in indexed and grouped forms, with exact encodings and `movprfx`-legal sequences. The configuration uses `+ssve-fp8fma` for assembly and `+sve2,+fp8fma` for disassembly, documenting the accepted feature aliases. Integration role is MC regression for the half-accumulate FP8 FMA family; risk is conflating bottom/top variants in opcode selection.
