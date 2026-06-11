# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfofp8min.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfofp8min.s`
Purpose: Positive coverage for OFP8 conversion instructions.
Important symbols/configuration: Uses `+experimental-zvfofp8min`; tests `vfncvtbf16.sat.f.f.w`, `vfncvt.f.f.q`, and `vfncvt.sat.f.f.q`, masked.
Dependencies/integration: Verifies `Zvfofp8min` gating on both XLENs with objdump round-trip.
Risks/study notes: The presence of a `bf16`-named saturating convert under OFP8 support is notable; likely shared conversion opcode territory worth tracing in TableGen/decoder definitions.
