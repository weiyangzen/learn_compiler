# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCA/CMakeLists.txt

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCA/CMakeLists.txt`
- Purpose: build rule for the RISC-V llvm-mca support library `LLVMRISCVTargetMCA`.
- Important symbols/configuration: only source listed is `RISCVCustomBehaviour.cpp`; linked components include `MCA`, `MC`, `MCParser`, `RISCVDesc`, `RISCVInfo`, `Support`, and `TargetParser`.
- Dependencies: shows MCA support sits on top of MC-layer target description rather than CodeGen.
- Integration role: adds the MCA helper library into the `RISCV` component.
- Risks: narrow source list means nearly all MCA behavior is centralized in `RISCVCustomBehaviour.cpp`; missing sources here would silently exclude support at build time.
- Study notes: useful for locating linkage boundaries: MCA support depends on descriptor/info libraries, not the GlobalISel backend.
