# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1w.s`
Positive regression for broadly legal `st1w` encodings under both `+sve` and `+sme`, including aliasing from `zN.{s,d}` to list form, VL-scaled immediates, and scalar register-offset mode with required `lsl #2`. Dependencies and role match the other `.s` files here: parser, encoder, objdump canonicalization, and disabled-SVE `<unknown>` fallback.
