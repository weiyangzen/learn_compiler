# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfminnm.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfminnm.s`
Positive encoding/feature-gating test for `bfminnm`, with predicated forms, `movprfx` compatibility, and exact bytes.

Integration role: MC regression coverage for BF16 min-number semantics. Study note: the opcode differs from `bfmin.s`, but the assembler contract is otherwise identical.
