# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/loongarch-eflags.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/loongarch-eflags.yaml`
Purpose: exhaustively checks LoongArch `e_flags` combinations for ABI float mode and object ABI version across ELF32/ELF64. Important symbols are `EF_LOONGARCH_ABI_*_FLOAT` and `EF_LOONGARCH_OBJABI_V*`; risk is incomplete decoding of combined bitfields.
