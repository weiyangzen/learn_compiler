# Research: sources/mold/third-party/tbb/src/tbbmalloc/shared_utils.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/shared_utils.h`
Purpose: small shared utilities for alignment, compile-time `Log2`, file parsing, and cache-line sizing. Important pieces: `alignDown`, `alignUp`, `alignUpGeneric`, `Log2`, custom `min`, `parseFileItem`, `parseFile`, and `rml::internal::estimatedCacheLineSize`. Dependencies: standard integer headers, `stdio.h`, and platform branches for MSVC/Solaris. Integration role: low-level helpers reused by allocator internals, especially size/bin calculations and Linux procfs/sysfs parsing. Risks/study notes: `alignUp/alignDown` assume power-of-two alignment, `Log2` only defines a base case for `1`, and `parseFile` silently ignores missing files/fields.
