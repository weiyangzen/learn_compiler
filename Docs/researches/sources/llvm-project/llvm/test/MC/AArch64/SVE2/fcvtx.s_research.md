# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtx.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtx.s`
Purpose: positive coverage for `fcvtx` encodings and legal MOVPRFX interactions. It tests two ordinary encodings and two prefixed sequences, under both `+sve2` and `+sme`, plus unknown disassembly without SVE2. Integration role is opcode locking for FP truncation/extract conversion and MOVPRFX compatibility; risk is that spacing/tab formatting in `CHECK-INST` is somewhat fragile. Study note: unlike the diagnostics file, this one proves both predicated and unpredicated `movprfx` are accepted before `fcvtx`.
