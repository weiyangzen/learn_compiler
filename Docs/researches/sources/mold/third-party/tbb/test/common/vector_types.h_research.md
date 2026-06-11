# Research: sources/mold/third-party/tbb/test/common/vector_types.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/vector_types.h`
Test support for SIMD/vector-type safety, especially stack alignment and copy/assignment behavior. `ClassWithVectorType<Mvec>` stores arrays of vector registers and uses stack temporaries in ctor/assignment/dtor paths to force aligned loads/stores; optional aliases and feature probes expose `ClassWithAVX`, `ClassWithSSE`, and `have_AVX()`. Integration role is ABI/codegen-sensitive testing; risks are compiler- and architecture-specific assumptions plus direct use of intrinsic types.
