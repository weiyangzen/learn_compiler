# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesmc.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesmc.s`
Positive encoding/disassembly test for `aesmc` on byte vectors. The key integration concern is feature gating: accepted with AES SVE extensions, rejected with plain `+sme`, and shown as `<unknown>` when `sve-aes` is absent in objdump.
