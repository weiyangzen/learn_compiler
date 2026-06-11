# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombinerHelper.h

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombinerHelper.h`
- Purpose: declares the SPIR-V combiner helper and its SPIR-V-specific match/apply routines.
- Important symbols/configuration:
  - Public methods cover the four combine families: distance, faceforward, transpose, matrix multiply.
  - Private helpers expose the matrix-lowering decomposition pipeline.
  - Stores `const SPIRVSubtarget &STI` for environment-sensitive matches.
- Dependencies: `SPIRVSubtarget.h` and LLVM `CombinerHelper`.
- Integration role: shared helper API consumed by generated combiner code from `SPIRVCombine.td`.
- Risks: none in the header beyond exposing a fairly stateful helper contract.
- Study notes: use this as the index for the implementation file.
