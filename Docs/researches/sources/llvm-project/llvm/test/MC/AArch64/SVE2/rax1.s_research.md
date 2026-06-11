# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rax1.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rax1.s`
Purpose: positive encode/decode coverage for `rax1 z*.d, z*.d, z*.d` under several equivalent feature combinations (`+sve2-sha3`, `+sve,+sve-sha3`, `+sme2p1,+sve-sha3`). Integration role is feature-alias regression coverage for SHA3 support and its SVE/SME2p1 interactions. Study note: the required-feature diagnostic is phrased as `sve or sme2p1 sve-sha3`, which is more complex than plain SVE2 tests.
