# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_BE-relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_BE-relocations.s`
Purpose: AArch64 big-endian ELF relocation test. `g` assembles `movz/movk` absolute chunks for `f`; data object `k` stores `f`, and `r` stores `Q-.` and `f-.` style PC-relative values; checks read raw instruction/data bytes as BE-ordered words. Integration role: verifies endianness-correct relocation application. Risk: byte-level expectations are highly encoding-sensitive.
