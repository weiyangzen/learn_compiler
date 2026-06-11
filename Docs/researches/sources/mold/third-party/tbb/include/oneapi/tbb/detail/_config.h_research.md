# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_config.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_config.h`
- Purpose: central compile-time feature/configuration header for TBB. It is macro-only policy infrastructure.
- Important symbols/configuration: calling convention macros (`__TBB_EXPORTED_FUNC`, `__TBB_EXPORTED_METHOD`), language level macros (`__TBB_CPP14_PRESENT`, etc.), compiler/library version detection (`__TBB_GCC_VERSION`, `__TBB_GLIBCXX_VERSION`, `__TBB_CLANG_VERSION`), debug/assert/profiling defaults (`TBB_USE_DEBUG`, `TBB_USE_ASSERT`, `TBB_USE_PROFILING_TOOLS`), exception support (`TBB_USE_EXCEPTIONS`), architecture/OS selectors, feature-detection macros for deduction guides, concepts, comparisons, nodiscard/fallthrough, sanitizer detection, preview feature toggles, deprecation annotations, and allocator/library bug workarounds.
- Dependencies: `<cstddef>`, optional `<version>`, and `_export.h`.
- Integration role: almost every TBB header keys behavior off these macros. It directly shapes ABI/export attributes, feature availability, implicit library linkage on MSVC, and conditional compilation for many container APIs.
- Risks: this file is a major portability surface. Small macro changes can alter API presence, exception behavior, or linkage. There are many compiler-version-specific branches and bug workarounds.
- Study notes: when a public header conditionally exposes deduction guides, concepts, or diagnostics, the controlling macro is usually defined here.
