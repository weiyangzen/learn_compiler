# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_small_pic_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_small_pic_relocations.s`
Purpose: primary ELF/x86-64 small PIC relocation suite. It covers `PC32`, local and cross-section `PLT32`, out-of-range external `@plt` with GOT/stub synthesis, `GOTPCREL`, `REX_GOTPCRELX`, `GOTOFF64`, anonymous constant-pool references, BSS zero-fill, and alternate text-section symbol offsets. Dependencies are slab layout plus absolute externals; integration role is broad end-to-end coverage for common x86-64 ELF fixups and relaxation-suppression details. Risk: broad but still value-centric; stub-elimination or dead-strip edge cases are mostly elsewhere.
