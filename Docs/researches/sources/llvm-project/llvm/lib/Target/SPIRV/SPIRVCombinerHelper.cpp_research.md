# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombinerHelper.cpp

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCombinerHelper.cpp`
- Purpose: implements SPIR-V-specific GlobalISel combines for vector math and matrix intrinsics.
- Important symbols/configuration:
  - `matchLengthToDistance` / `applySPIRVDistance`: replace `spv_length(g_fsub ...)` with `spv_distance`.
  - `matchSelectToFaceForward` / `applySPIRVFaceForward`: recognize `select` patterns equivalent to `faceforward`; gated to shader targets via `STI.isShader()`.
  - `matchMatrixTranspose` / `applyMatrixTranspose`: convert `matrix_transpose` intrinsic to copy or `G_SHUFFLE_VECTOR`.
  - `matchMatrixMultiply` / `applyMatrixMultiply`: lower `matrix_multiply` by extracting rows/columns, computing dot products, then rebuilding the result.
  - Helpers `extractColumns`, `extractRows`, `computeDotProduct(s)`, `getDotProductVectorType` manage matrix decomposition and SPIR-V type assignment.
- Dependencies: `SPIRVGlobalRegistry`, `SPIRVUtils`, GlobalISel pattern matching (`MIPatternMatch`), SPIR-V intrinsics, machine builder/type utilities.
- Integration role: performs target-aware IR normalization so later legalization/emission can use SPIR-V-friendly intrinsics and simpler instruction shapes.
- Risks:
  - Pattern matching is shape-sensitive; semantically equivalent but differently formed IR will miss combines.
  - `applySPIRVFaceForward` aggressively erases dependent instructions after replacement; correctness depends on the matched-use assumptions holding.
  - `computeDotProduct` chooses `spv_udot` for non-float vector cases; signedness handling is not visible here.
  - `getDotProductVectorType` depends on a `spv_assign_type` side-effect intrinsic to recover scalar result type.
- Study notes: matrix code is easiest to follow by tracking storage order assumptions in the shuffle masks; faceforward is the most brittle matcher.
