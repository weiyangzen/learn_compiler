# Research: sources/mold/third-party/mimalloc/src/alloc-override.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/alloc-override.c`
- Provides libc/C++ operator override glue when `MI_MALLOC_OVERRIDE` is enabled, but only when included from `alloc.c`.
- Important symbols/macros are the forwarding/aliasing helpers (`MI_FORWARD*`), Apple interposition tables, exported `malloc/calloc/realloc/free` shims, C++ `new/delete` overloads, and GNU/Clang Itanium-mangled operator symbols for C builds.
- Dependencies are heavily platform- and toolchain-specific: GCC/Clang alias attributes, Apple `__interpose`, glibc/`__libc_*` hooks, WASI hooks, C++ ABI mangled names, and mimalloc public APIs such as `mi_malloc`, `mi_free`, `mi_new_aligned`, `mi_posix_memalign`.
- Integration role is process-wide allocator replacement. It is the boundary between mimalloc internals and host runtime symbol resolution.
- Risks/study notes: override behavior is conditional and subtle across Apple, Linux, Windows, C vs C++, static vs shared linking, and tracking builds. Mismatched build flags here can produce partial interposition, duplicate symbols, or runtime allocator mixing.
