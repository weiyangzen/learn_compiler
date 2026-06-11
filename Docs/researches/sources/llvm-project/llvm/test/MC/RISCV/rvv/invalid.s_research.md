# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/invalid.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/invalid.s`
Purpose: broad negative test suite for RVV parser/semantic validation: malformed `vset{,i}vli`, bad masks, bad immediates, illegal overlap rules, illegal grouped-register alignment for whole-register moves/loads/stores, and invalid temporary register usage in pseudo compares. Important symbols include many `CHECK-ERROR-LABEL` anchors that tie specific diagnostics to specific bad instructions, especially overlap rules like “destination vector register group cannot overlap the mask register/source vector register group.” Integration role: this is one of the main guardrails for assembler diagnostics and semantic checks beyond simple opcode lookup. Risks/study notes: many lines encode policy rather than raw ISA bits, so changes here usually imply parser/validator logic changes, not just tablegen updates.
