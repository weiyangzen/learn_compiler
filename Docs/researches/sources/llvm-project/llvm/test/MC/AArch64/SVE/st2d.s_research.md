# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2d.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2d.s`
Positive `st2d` encoding/disassembly coverage for register-offset (`lsl #3`) and `mul vl` forms, accepted under `+sve` and `+sme`. It integrates as a width-specialized pair-store regression, with exact encoding bytes and unknown-disassembly fallback ensuring both assembler and disassembler tables stay aligned.
