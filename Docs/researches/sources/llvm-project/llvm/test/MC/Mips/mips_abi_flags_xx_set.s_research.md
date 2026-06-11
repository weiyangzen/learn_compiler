# Research: sources/llvm-project/llvm/test/MC/Mips/mips_abi_flags_xx_set.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips_abi_flags_xx_set.s`
- Purpose/coverage: similar to the previous file, but adds `.set fp=64` after `.module fp=xx` and checks assembly re-emission plus final `.MIPS.abiflags` contents.
- Notes: Important symbol/config detail is the coexistence of module-level FP mode and later `.set` state. The object check still expects `FP ABI: Hard float (32-bit CPU, Any FPU)`, so this is specifically guarding effective ABI-flag behavior vs textual state changes.
