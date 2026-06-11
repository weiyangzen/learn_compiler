# Research: sources/llvm-project/llvm/test/MC/X86/x86-evenDirective.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86-evenDirective.s`
This file validates the `.even` directive in X86 object emission by inspecting `.text` section bytes with `llvm-readobj -S --sd`. The inserted `0x90` padding shows that `.even` aligns to an even address using `nop` in text, and the second half proves no padding when already aligned. Integration role: assembler directive lowering into section contents. Risk is target-policy specific: it assumes text padding uses NOP, not zero-fill.
