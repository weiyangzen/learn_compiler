# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch_extension-negative.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch_extension-negative.s`
Negative counterpart for `.arch_extension`. It disables `sve2p1`, `sve-b16b16`, and `sve-aes2` after enabling them and verifies the right feature errors.

Integration role: ensures `.arch_extension` state changes match `.arch` behavior. Study note: this file is about frontend feature bookkeeping, not opcode parsing.
