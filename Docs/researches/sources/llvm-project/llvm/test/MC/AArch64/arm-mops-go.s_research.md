# Research: sources/llvm-project/llvm/test/MC/AArch64/arm-mops-go.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm-mops-go.s`
- Purpose: positive encode/decode coverage for FEAT_MOPS_GO instructions `setgop`, `setgom`, `setgoe` and their `n`, `t`, `tn` variants.
- Important symbols/configuration: every instruction is gated by both `mops-go` and `mte`; all use post-indexed writeback syntax `[x3]!, x2!`.
- Dependencies/integration: full MC/object/objdump/re-encoding test path with `<unknown>` when features are disabled.
- Risks/study notes: opcode-family differences are isolated mostly in the second byte, making the file a good map of variant-bit layout.
