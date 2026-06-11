# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCallLowering.h

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCallLowering.h`
- Purpose: declares the SPIR-V `CallLowering` implementation and its indirect-call helper payload.
- Important symbols/configuration:
  - `SPIRVCallLowering : public CallLowering`
  - `SPIRVGlobalRegistry *GR` stores the backend type/global registry dependency.
  - `SPIRVIndirectCall` records delayed typing inputs for indirect function pointers.
  - Overrides: `lowerReturn`, `lowerFormalArguments`, `lowerCall`.
- Dependencies: `SPIRVGlobalRegistry.h` and LLVM GlobalISel `CallLowering`.
- Integration role: public interface used by the target’s GlobalISel pipeline.
- Risks: header reflects the implementation’s dependence on mutable global-registry state.
- Study notes: useful as a map of the main lowering responsibilities before diving into the `.cpp`.
