# Research: sources/mold/third-party/blake3/c/cmake/BLAKE3/ContinuousIntegration.cmake

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/cmake/BLAKE3/ContinuousIntegration.cmake`
- Purpose: defines a CI/testing-only build of BLAKE3 with aggressive feature-matrix control and sanitizer/hardening flags.
- Important configuration: creates `blake3-testing`, conditionally adds `blake3_tbb.cpp`, selects asm or intrinsics sources based on `BLAKE3_SIMD_TYPE`, and applies per-feature disables with `BLAKE3_NO_*`. Adds `blake3-asm-test` executable and a `ctest --build-and-test` driven `blake3-testing` test.
- Dependencies: requires the main `blake3` target to already exist because it copies compile definitions/options/include dirs/link libraries/options from it. Uses `CTest`.
- Integration role: CI harness for validating alternate SIMD backends and compiler configurations without polluting the main library target.
- Risks: likely bug/footgun in `target_sources(blake3-testing PRIVATE ${BLAKE3_AMD64_ASM_SOURCES})` because this file populates `BLAKE3_TESTING_AMD64_ASM_SOURCES`; if the main variable is not set elsewhere, intended asm files may be omitted. Also many hardening flags are GCC/Clang-specific and may not generalize.
- Study notes: the design deliberately duplicates the library target so CI can vary backends independently. The test executable is the `main.c` harness, not the simple example.
