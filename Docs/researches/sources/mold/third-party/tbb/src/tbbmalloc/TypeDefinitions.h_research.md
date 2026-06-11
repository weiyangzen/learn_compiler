# Research: sources/mold/third-party/tbb/src/tbbmalloc/TypeDefinitions.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/TypeDefinitions.h`
Architecture and threading-model detection header for `tbbmalloc`.

- Important symbols/configuration: sets `__ARCH_x86_64`, `__ARCH_ipf`, `__ARCH_x86_32`, or `__ARCH_other`; selects `USE_WINTHREAD` on Windows and `USE_PTHREAD` otherwise; forces `__STDC_LIMIT_MACROS`; then includes `Customize.h` and `shared_utils.h`.
- Dependencies: preprocessor-only until it includes customization/shared utility headers.
- Integration role: normalizes platform feature macros early so the allocator codebase can branch on a stable local vocabulary.
- Risks: architecture detection is intentionally coarse; non-x86 Unix-like targets collapse into `__ARCH_other`, so any hidden assumptions elsewhere matter; comments imply this is the canonical place for allocator-side customization injection.
- Study notes: read this before deeper allocator files to understand which platform macros the rest of `tbbmalloc` is expected to use.
