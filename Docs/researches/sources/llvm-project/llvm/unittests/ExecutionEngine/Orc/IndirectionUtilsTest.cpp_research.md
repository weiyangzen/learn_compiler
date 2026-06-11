# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/IndirectionUtilsTest.cpp

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/IndirectionUtilsTest.cpp`
- Purpose: tests stub generation in `IndirectionUtils.h`.
- Important symbols: `createImplPointer` and `makeStub` are applied to a function with `sret` and `byval` attributes; the resulting IR is inspected for a load followed by a tail call carrying the expected attributes.
- Dependencies: ORC indirection utilities, LLVM IR types/attributes, and helper builders from `OrcTestCommon.h`.
- Integration role: validates that ORC-generated call-through stubs preserve ABI-relevant calling-convention metadata instead of just shape-compatible function types.
- Risks / study notes: this is a narrow but high-value ABI test; losing `sret`/`byval` propagation would break real calls even if symbol lookup succeeded. The test checks IR structure, not machine code.
