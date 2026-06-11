# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_export.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_export.h`
- Purpose: defines symbol visibility/export macros for TBB component builds.
- Important symbols: `__TBB_EXPORT` platform mapping, and build-conditioned `TBB_EXPORT`, `TBBMALLOC_EXPORT`, `TBBMALLOCPROXY_EXPORT`, `TBBBIND_EXPORT`.
- Platform behavior: MinGW uses `__declspec(dllexport)`, Unix/macOS use default visibility attribute, Windows relies more on `.def` files and leaves `__TBB_EXPORT` empty there.
- Dependencies: none besides preprocessor environment.
- Integration role: consumed by declarations in headers like `_assert.h` and `_exception.h` to keep shared-library symbols visible.
- Risks: incorrect build macro setup changes exported ABI surface.
- Study notes: simple but ABI-relevant; this header underpins all exported function/class declarations.
