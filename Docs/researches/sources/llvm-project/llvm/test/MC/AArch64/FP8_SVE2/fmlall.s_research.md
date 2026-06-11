# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlall.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlall.s`
Positive encoding suite for all four widened FP8 FMA variants, each in indexed and whole-group forms and with `movprfx` examples. The important pattern is that only a few opcode bits distinguish `bb/bt/tb/tt`, so the register/encoding cross-product is valuable regression coverage. Integration role is assembler/disassembler verification for the full widened family; main risk is opcode aliasing across quadrant variants.
