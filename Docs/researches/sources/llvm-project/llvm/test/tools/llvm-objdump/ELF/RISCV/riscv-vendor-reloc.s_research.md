# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/riscv-vendor-reloc.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/riscv-vendor-reloc.s`
Purpose: checks vendor-specific relocation name resolution when `R_RISCV_VENDOR` prefixes a custom relocation, and fallback behavior when pairing is invalid or vendor unknown. Important symbols/vendors are `QUALCOMM`, `ANDES`, `UNKNOWN_VENDOR`, and custom relocations like `R_RISCV_CUSTOM192`. Integration role is relocation post-processing in both `-r` and `-dr` modes; risk is pairing logic tied to psABI rules and relocation ordering.
