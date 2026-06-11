# Research: sources/llvm-project/llvm/test/MC/X86/x86_64-imm-widths.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_64-imm-widths.s`
This test focuses on immediate-width selection in x86_64: whether the assembler picks sign-extended imm8 encodings, full-width imm32 encodings, or `movabsq` for large constants. It checks representative `addb/addw/addl/addq` and `movq` cases around signed/unsigned boundaries like `0x7F`, `0x80`, `0xFF80`, `0xFFFFFFFF`, and `0xFFFFFFFF80000000`. Integration role: instruction selection within the assembler encoder, especially sign-extension rules. Risk is subtle semantic drift if immediates are treated as unsigned too early or canonical forms change.
