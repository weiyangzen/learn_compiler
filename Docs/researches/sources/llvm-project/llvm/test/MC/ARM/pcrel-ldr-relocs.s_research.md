# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-ldr-relocs.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-ldr-relocs.s`
Cross-mode relocation test for `ldr`/`ldrb` literal forms, with ARM using `R_ARM_LDR_PC_G0` and Thumb using `R_ARM_THM_PC12`. It also checks addend reconstruction for positive, zero, and negative adjusted references like `foo2-8` or `foo1+8`. This is core relocation coverage for the common literal-load path.
