# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVAsmBackend.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVAsmBackend.cpp`
- Purpose: assembler backend for RISC-V ELF/Mach-O, handling fixup metadata, relaxation, relocation emission, alignment/DWARF relaxation, NOP emission, and object-writer selection.
- Important symbols/configuration: hidden flags `riscv-uleb128-reloc` and `riscv-align-rvc`; `getFixupKindInfo`; `fixupNeedsRelaxationAdvanced`; `getRelaxedOpcode`; `relaxInstruction`; `relaxAlign`; `relaxDwarfLineAddr`; `relaxDwarfCFA`; `evaluateFixup`; `addReloc`; `applyFixup`; `DarwinRISCVAsmBackend`.
- Dependencies: `RISCVFixupKinds`, ELF relocation tables, `RISCVRVC::uncompress`, MC fragment/fixup/object-writer APIs, target features like `FeatureExactAssembly`, vendor extensions (`Xqcilb`, `Xqcili`), and many RISC-V relocation encodings.
- Integration role: this is the MC layer that turns encoded instructions plus symbolic expressions into correct relocations/relaxed encodings. It also injects RISC-V-specific relocations such as `R_RISCV_RELAX`, `R_RISCV_ALIGN`, vendor relocations, and `%pcrel_hi/%pcrel_lo` pairing behavior.
- Risks: this file is high stakes. Range checks, bitfield packing in `adjustFixupValue`, and relaxation transitions must exactly match ISA/ABI specs. The logic around linker relaxation, subsection layout order, PC-relative resolution, vendor relocations, and Mach-O divergence is easy to regress. Several compressed/vendor cases are subtle and extension-gated.
- Study notes: the critical path is `evaluateFixup -> addReloc -> applyFixup`, with `getRelaxedOpcode/relaxInstruction` handling branch/jump expansion. `adjustFixupValue` is the authoritative encoding map for many relocation/fixup forms.
