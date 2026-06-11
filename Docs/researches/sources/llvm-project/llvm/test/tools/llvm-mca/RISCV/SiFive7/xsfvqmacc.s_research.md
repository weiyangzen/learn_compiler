# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/xsfvqmacc.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/xsfvqmacc.s`
Purpose: tests X280 scheduling for two SiFive quantized MAC extension instructions: `sf.vqmacc.2x8x2` and `sf.vqmacc.4x8x4`, enabled by `+xsfvqmaccqoq,+xsfvqmaccdod`.

Important symbols/config: the dual `-mattr` string is required. The test uses `SEW=e8` with different LMUL legality per opcode, and `FileCheck` distinguishes `SF_VQMACC_2x8x2` from `SF_VQMACC_4x8x4` while showing similar scaling patterns.

Dependencies/integration: covers assembler acceptance plus scheduling metadata for SiFive’s custom low-precision vector MAC family. It extends the X280 vendor-extension suite into quantized arithmetic.

Risks/study notes: the two opcodes share near-identical modeled behavior here; if hardware should diverge more, this test would not catch it. Register grouping legality is implicit in the chosen cases, so future operand-constraint changes could require synchronized updates.
