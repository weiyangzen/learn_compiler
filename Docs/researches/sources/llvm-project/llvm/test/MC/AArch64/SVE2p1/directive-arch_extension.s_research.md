# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch_extension.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/directive-arch_extension.s`
Positive `.arch_extension` test enabling `sve2p1`, `sve-b16b16`, and `sve-aes2` before assembling representative instructions.

Integration role: directive acceptance and feature propagation coverage. Study note: together with the negative file, this documents the extension-state model the assembler exposes.
