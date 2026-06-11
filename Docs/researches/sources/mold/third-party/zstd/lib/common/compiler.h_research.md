# Research: sources/mold/third-party/zstd/lib/common/compiler.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/compiler.h`
- Purpose/role: central compiler/target portability header defining inlining, noinline, target attributes, prefetching, branch prediction, alignment, sanitizer workarounds, and selected SIMD feature macros. Important macros include `FORCE_INLINE_TEMPLATE`, `MEM_STATIC`, `BMI2_TARGET_ATTRIBUTE`, `LIKELY`/`UNLIKELY`, `ZSTD_FALLTHROUGH`, and sanitizer-specific pointer helpers like `ZSTD_wrappedPtrAdd()`.
- Risks/study notes: this file directly shapes codegen and UB/sanitizer behavior, so build flags materially affect semantics and performance. The pointer-overflow and ASAN/MSAN sections are especially relevant when investigating “intentional UB avoidance” in decompression hot paths.
