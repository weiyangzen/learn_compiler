# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/vsetvl-alt.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/vsetvl-alt.s`
Purpose: positive coverage for alternate SEW encodings `e8alt` and `e16alt` in `vsetvli`/`vsetivli` under experimental vector FP8-related extensions. Important dependencies are `+experimental-zvfbfa` and `+experimental-zvfofp8min`, with both assembly and objdump round-trip checks. Integration role: validates parser/printer support for experimental vtype spellings and their exact encodings. Risk/study note: experimental extension names and accepted SEW spellings are likely to evolve, so this file is particularly sensitive to spec updates.
