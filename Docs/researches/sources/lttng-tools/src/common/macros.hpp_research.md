# Research: sources/lttng-tools/src/common/macros.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/macros.hpp`
- Purpose: defines core project-wide utility macros/templates for assertions, safe-ish raw allocation, POD/triviality enforcement around `malloc/free/memcpy/memset`, diagnostics suppression, linkage helpers, and `container_of`.
- Important symbols: `LTTNG_ASSERT`, `zmalloc`, typed `calloc`/`malloc`, deleted `free`/`memcpy`/`memmove` overload guards, `LTTNG_PACKED`, `ATTR_FORMAT_PRINTF`, `lttng_strncpy`, and `lttng::utils::container_of`.
- Dependencies/integration: foundational header used everywhere in this subset; it mixes C macro conventions with C++ template metaprogramming to constrain unsafe libc patterns.
- Risks/study notes: the typed `malloc` wrappers shadow libc names and can be confusing; safety checks rely on type traits and are intentionally relaxed for older GCC; `container_of` depends on member-pointer offset computation and is used heavily in polymorphic C-style structs.
