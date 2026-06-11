# Research: sources/llvm-project/llvm/test/MC/X86/gnux32-dwarf-gen.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/gnux32-dwarf-gen.s`
Purpose: compare DWARF assembler output for normal x86-64 ABI vs x32 ABI. Important symbols/config: same source assembled with `x86_64-pc-linux-gnu` and `x86_64-pc-linux-gnux32`, with only `addr_size` expected to differ (`0x08` vs `0x04`). Integration role: verifies target triple drives debug-info address-size selection; risk/study note: especially relevant for toolchains that support multiple ABIs on one ISA.
