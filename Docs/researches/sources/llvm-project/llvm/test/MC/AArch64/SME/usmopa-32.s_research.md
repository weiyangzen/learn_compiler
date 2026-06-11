# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-32.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/usmopa-32.s`
Positive encoding/disassembly test for mixed-sign outer-product accumulate `usmopa` into `za?.s`. It uses baseline SME, byte Z-register sources, and the standard predicate/destination grammar, but with another distinct opcode family. Study note: “usm” indicates unsigned-by-signed mixing, so this file rounds out signedness coverage for 32-bit destinations.
