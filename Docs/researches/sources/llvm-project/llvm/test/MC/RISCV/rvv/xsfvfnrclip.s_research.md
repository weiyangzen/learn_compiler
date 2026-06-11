# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfnrclip.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfnrclip.s`
Purpose: Tests SiFive ranged FP32-to-int8 clip instructions.
Important symbols/configuration: Requires `+v,+xsfvfnrclipxfqf`; covers unsigned/signed forms `sf.vfnrclip.xu.f.qf` and `sf.vfnrclip.x.f.qf`, each masked and unmasked. Encodings differ by mask bit and signedness opcode.
Dependencies/integration: Depends on RISCV vector mask operand handling and extension predicate `XSfvfnrclipxfqf`. Only `riscv64` is exercised here.
Risks/study notes: Masked forms disassemble without repeating `v0.t` in `CHECK-INST`, so the mnemonic canonicalization is intentionally minimal. Study the mask-bit differences in bytes to understand LLVM’s custom masked-op formatting.
