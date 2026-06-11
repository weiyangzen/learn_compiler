# Research: sources/llvm-project/llvm/test/MC/ARM/neon-sub-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-sub-encoding.s`
Purpose: encoding coverage for subtract-like NEON families: plain `vsub`, widening `vsubl`/`vsubw`, halving `vhsub`, saturating `vqsub`, and narrowing high-half forms `vsubhn`/`vrsubhn`, with explicit and implied-destination syntax. Important symbols/config: checks integer and `f32` subtract, signed/unsigned widening, and many register-number combinations that expose operand-field packing. Dependencies/integration: exercises arithmetic opcode selection, alias canonicalization for 2-operand forms, and mixed-width `q`/`d` widening/narrowing operations. Risks/study notes: broad and useful as a companion to multiply/add tests; negative saturation semantics are not runtime-tested here, only encodings.
