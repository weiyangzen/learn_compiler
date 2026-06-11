# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/attribute.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/attribute.s`
- Purpose/integration: positive RISC-V attribute decode test for both rv32 and rv64 objects via `llvm-readobj --arch-specific` and `llvm-readelf -A`.
- Key/risk/study: visible tags are `Tag_stack_align`, `Tag_arch`, `Tag_unaligned_access`, and privilege spec version fields; the main risk area is pretty-printing consistency across 32/64-bit class differences.
