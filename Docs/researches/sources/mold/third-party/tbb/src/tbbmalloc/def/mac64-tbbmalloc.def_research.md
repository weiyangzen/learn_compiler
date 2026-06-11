# Research: sources/mold/third-party/tbb/src/tbbmalloc/def/mac64-tbbmalloc.def

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/def/mac64-tbbmalloc.def`
- Purpose: exported symbol list for macOS 64-bit builds.
- Exported API: underscore-prefixed Mach-O symbols for scalable allocation APIs, safer wrappers, `__TBB_malloc_free_definite_size`, and pool APIs with Itanium-style mangling.
- Notable difference: unlike Linux version scripts, this is a plain allowlist rather than global/local pattern filtering.
- Integration role: constrains the Mach-O exported namespace for the allocator dynamic library.
- Risks: every public symbol must be explicitly listed; omissions directly remove API surface. macOS name decoration differs from ELF/PE, so symbols cannot be copied mechanically from other def files.
