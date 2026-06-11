# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-across.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-across.s`
Purpose: encoding coverage for across-vector reductions. Important instructions are `saddlv/uaddlv`, integer min/max/add reductions, and FP reduction ops like `fmaxnmv/fminv`; integration is reduction opcode selection across lane widths, with risk in result-register class/size mismatches.
