# Research: sources/mold/third-party/tbb/src/tbbmalloc/def/lin32-tbbmalloc.def

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/def/lin32-tbbmalloc.def`
- Purpose: ELF version-script style export control for 32-bit Linux builds of `tbbmalloc`.
- Exported API: scalable allocation entry points (`scalable_malloc/free/realloc/calloc`, aligned APIs, `scalable_msize`, allocation mode/command) plus “safer” wrappers and pool APIs with 32-bit-mangled C++ names.
- Hidden/local symbols: wildcard-hides most internal `rml`, `tbb`, `__TBB`, ITT, and Intel compiler runtime symbols.
- Integration role: defines the shared-library ABI surface seen by dynamic linkers and consumers; protects internal allocator implementation from accidental symbol export.
- Risks: mangled pool symbol names are architecture/compiler-ABI sensitive; changes to signatures or namespace mangling require synchronized updates here. Missing exports would break runtime linking even if code compiles.
