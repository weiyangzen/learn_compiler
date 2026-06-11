# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchELFStreamer.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchELFStreamer.cpp`
- Purpose: ELF-specific target streamer that computes ABI and writes LoongArch ELF header flags.
- Important symbols: `LoongArchTargetELFStreamer`, `finish`, local `LoongArchELFStreamer`, `createLoongArchELFStreamer`.
- Dependencies: `LoongArchAsmBackend` target options for ABI name, `LoongArchABI::computeTargetABI`, `ELFObjectWriter` e_flags constants.
- Integration role: binds subtarget features and assembler options into final ELF metadata such as `EF_LOONGARCH_OBJABI_V1` and float ABI flags.
- Risks/study notes: `.option` directive handlers are currently no-ops for ELF objects; ABI must be initialized before `finish()` or it hits `llvm_unreachable`.
