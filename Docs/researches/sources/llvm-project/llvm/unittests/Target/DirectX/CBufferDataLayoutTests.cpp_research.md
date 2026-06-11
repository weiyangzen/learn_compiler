# Research: sources/llvm-project/llvm/unittests/Target/DirectX/CBufferDataLayoutTests.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/DirectX/CBufferDataLayoutTests.cpp`
- Purpose: exhaustive layout verification for DirectX constant-buffer legacy packing rules.
- Important symbols/config: helper `checkLegacyLayout` asserts byte sizes for scalar, vector, array, nested-array, struct, and nested-struct combinations over 16/32/64-bit element types; test runs it for both float and integer families.
- Dependencies/integration: uses `dxil::CBufferDataLayout` with an explicit `DataLayout` and `legacy` flag set true.
- Risks/study notes: expected sizes encode HLSL/DXIL-specific packing, not generic LLVM ABI layout; this file is effectively a reference corpus for constant-buffer packing edge cases.
