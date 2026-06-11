# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/CMakeLists.txt

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/CMakeLists.txt`
- Purpose: build rule for the RISC-V MC target-description library `LLVMRISCVDesc`.
- Important symbols/configuration: compiles assembler backend, object writers, MC expression/object-file support, instruction printer/emitter, constant materialization support, and target streamer code. Links `BinaryFormat`, `MC`, `RISCVInfo`, `Support`, `TargetParser`.
- Dependencies: this is the central MC-layer aggregation point beneath assembler/disassembler/MCA users.
- Integration role: packages the descriptor layer into the `RISCV` component.
- Risks: `RISCVMatInt.cpp` being part of MCDesc highlights that immediate-materialization knowledge is shared between MC and CodeGen; changes there can ripple broadly.
- Study notes: useful as an architectural index for where MC-level behavior lives versus CodeGen/GISel.
