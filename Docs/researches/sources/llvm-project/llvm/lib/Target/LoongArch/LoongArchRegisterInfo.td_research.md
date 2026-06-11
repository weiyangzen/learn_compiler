# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.td

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchRegisterInfo.td`
Purpose: canonical TableGen description of LoongArch register files, register classes, subregister relationships, DWARF mappings, and allocator ordering.
Important symbols/configuration: base classes `LoongArchReg*`; subreg indices `sub_32`, `sub_64`, `sub_128`; GPRs `R0..R31` with ABI alias names; `GRLenVT`/`GRLenRI` switch width by hardware mode; register classes `GPR`, `GPRT`, `GPRJR`, `GPRNoR0R1`, `FPR32`, `FPR64`, `CFR`, `FCSR`, `LSX128`, `LASX256`, `SCR`.
Dependencies: generated consumers in register info, instruction defs, asm printer/parser, DWARF info, and vector instruction files.
Integration role: this file defines the structural register model the rest of the backend uses, including aliasing between FP and vector registers (`VR#` aliased to `F#_64`, `XR#` to `VR#`).
Risks: register-class ordering affects allocation heuristics; aliasing/subregister choices affect copy/extract/insert legality and debug info. Special classes like `GPRNoR0R1` encode semantic hazards for specific instructions.
Study notes: pay attention to class intent comments; several later files directly depend on these specialized subsets, especially CSR exchange and indirect-jump restrictions.
