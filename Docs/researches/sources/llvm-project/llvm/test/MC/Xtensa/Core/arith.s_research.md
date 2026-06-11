# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/arith.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/arith.s`
This Xtensa core test covers arithmetic/logical encodings such as `abs`, `add`, `addi`, `addmi`, scaled adds/subs (`addx2/4/8`, `subx2/4/8`), `neg`, `or`, `sub`, and `xor`. It demonstrates operand aliases like `sp` mapping to `a1` and uses `CHECK-INST` plus exact encoding bytes. Integration role: foundational instruction encoder coverage for the Xtensa backend. Study note: comments annotate instruction formats (`RRR`, `RRI8`), which makes this file a compact reference for Xtensa operand classes.
