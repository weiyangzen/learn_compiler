# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.td

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterInfo.td`
- Purpose: tablegen definition of SPIR-V register classes and pointer/vector value types used by the backend.
- Important symbols/configuration: pointer value type `p64`, vector pointer type `v2p64`, register classes `TYPE`, `iID`, `fID`, `pID`, `viID`, `vfID`, `vpID`, aggregate `ID`, and mixed `ANY`.
- Dependencies: tablegen base classes like `PtrValueType`, `Register`, `RegisterClass`, `VTVec`.
- Integration role: establishes the backend’s typed-register abstraction. `ANY` exists because some SPIR-V ops like `OpName` can reference both type IDs and value IDs.
- Risks: many classes are modeled with LLVM value types like `i64`/`p64` regardless of actual SPIR-V type richness; later registry/type metadata is therefore essential for semantic correctness.
- Study notes: comments clarify that this is not a hardware register file, but a vehicle for instruction selection/pattern matching.
