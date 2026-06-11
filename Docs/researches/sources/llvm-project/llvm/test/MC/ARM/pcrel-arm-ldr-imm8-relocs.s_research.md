# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-arm-ldr-imm8-relocs.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-arm-ldr-imm8-relocs.s`
ARM-mode relocation test for literal-form `ldrh`, `ldrsb`, `ldrsh`, and `ldrd` using imm8-style PC-relative encodings. Important configuration is `.arm` plus checks for repeated `R_ARM_LDRS_PC_G0` relocations and addends formatted either decimal or hex in objdump. It validates the less common signed/halfword literal relocation path, with risk concentrated in addend decoding.
