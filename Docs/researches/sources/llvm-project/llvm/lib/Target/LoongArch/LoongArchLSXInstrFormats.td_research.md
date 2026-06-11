# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLSXInstrFormats.td

Source group: `group-006523-6d5da9b44aef`
Grouped report: `Docs/researches/groups/group-006523-6d5da9b44aef_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLSXInstrFormats.td`

- Purpose: defines reusable binary instruction formats for the LSX 128-bit vector extension. It is the LSX-side analogue of the LASX/LBT format files and exists to standardize operand-bit placement across many vector instructions.
- Important symbols/configuration: format classes cover immediate widths from 1 to 12 bits and operand mixes across vector, scalar, and condition destinations: `Fmt1RI13_VI`, `Fmt2R_VV/VR/CV`, `Fmt2RI{1..12}_*`, `Fmt2RI8I{1..4}_VRII`, `Fmt3R_VVV/VVR/VRR`, and `Fmt4R_VVVV`. Naming encodes operand kinds directly: `V` for vector register, `R` for general register, `C` for condition register.
- Dependencies: built on `LAInst`, `deriveInsnMnemonic<NAME>.ret`, register classes like vector register operands (`vd/vj/vk/va`), `GPR`, and immediate operand defs (`uimm*`, signed/shifted variants are presumably supplied elsewhere when these formats are instantiated). This file is format-only; it contains no concrete instructions or patterns.
- Integration role: provides the bitfield and assembly-string templates used by LSX instruction definition files. It also serves as the structural model mirrored by LASX wrappers in `LoongArchLASXInstrInfo.td`, where many LASX helper classes are thin aliases over corresponding `Fmt*` classes with `LASX256` operands.
- Risks: because the classes differ only slightly in immediate width and operand kind/order, accidental misuse during instruction instantiation is easy and would silently encode wrong fields. The `Fmt2RI8I*` families are particularly error-prone because they pack two immediates plus a scalar base register into adjacent high bits.
- Study notes: memorize the naming scheme before reading concrete LSX/LASX instruction files. Once `Fmt2RI3_VVI` means “vector dst, vector src, 3-bit imm” and `Fmt3R_VVR` means “vector dst, vector src, scalar src”, the higher-level instruction files become mostly opcode tables plus semantic patterns rather than raw encoding work.
