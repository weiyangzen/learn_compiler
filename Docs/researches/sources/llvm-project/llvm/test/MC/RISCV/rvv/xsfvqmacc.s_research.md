# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvqmacc.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvqmacc.s`
Purpose: Positive tests for SiFive int8 matrix MAC instructions in two geometry families.
Important symbols/configuration: Enabled with `+v,+xsfvqmaccqoq,+xsfvqmaccdod`; covers signed/unsigned combinations for `2x8x2` (`dod`) and `4x8x4` (`qoq`) plus a `v0` destination case.
Dependencies/integration: Verifies extension-specific gating messages differ by instruction shape: `XSfvqmaccdod` vs `XSfvqmaccqoq`.
Risks/study notes: Good reference for how one mnemonic family is split across two feature bits. The opcode high nibble changes systematically with signedness.
