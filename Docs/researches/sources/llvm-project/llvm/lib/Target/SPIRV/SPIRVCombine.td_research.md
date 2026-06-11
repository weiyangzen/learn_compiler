# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombine.td

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombine.td`
- Purpose: defines GlobalISel combine rules for SPIR-V-specific pre-legalizer canonicalizations.
- Important symbols/configuration:
  - `vector_length_sub_to_distance_lowering`: `spv_length(X - Y)` -> `spv_distance(X, Y)`.
  - `vector_select_to_faceforward_lowering`: `select(fcmp(dot(...),0), N, -N)` -> `spv_faceforward(...)`.
  - `matrix_transpose_lowering`: lowers `matrix_transpose` intrinsic.
  - `matrix_multiply_lowering`: lowers `matrix_multiply` intrinsic.
  - `SPIRVPreLegalizerCombiner` aggregates the rules and exposes `tryCombineAllImpl`.
- Dependencies: `llvm/Target/GlobalISel/Combine.td` and helper methods implemented in `SPIRVCombinerHelper`.
- Integration role: declarative hook that connects the combiner driver to SPIR-V-specific matcher/apply routines.
- Risks: rule coverage is only as strong as helper-side pattern matching; all combines are pre-legalizer only here.
- Study notes: this file is the dispatch layer; the semantics live in `SPIRVCombinerHelper.cpp`.
