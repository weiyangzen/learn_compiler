# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch-negative.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch-negative.s`
Negative test for `.arch` feature toggling. It proves enabling then disabling `sve2p1`, `sve-b16b16`, or `sve-aes2` makes `sclamp`, `bfadd`, and `aesdimc` reject with the corresponding feature error.

Integration role: assembler directive semantics, not instruction encoding. Study note: useful for understanding that `.arch` mutates per-file feature state used by subsequent parsing.
