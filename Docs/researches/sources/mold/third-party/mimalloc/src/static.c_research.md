# Research: sources/mold/third-party/mimalloc/src/static.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/src/static.c`
Purpose: builds a single translation unit version of mimalloc intended for static override linking, so allocator symbols can outrank libc allocation functions.

Important symbols/configuration: feature-test macros are adjusted before includes; the file directly `#include`s all major implementation `.c` files, plus the OS X zone override when `MI_OSX_ZONE` is enabled.

Dependencies/integration: this is a build-composition file, not runtime logic; it depends on the included sources remaining self-consistent when compiled together.

Risks/study notes: TU amalgamation can change warning behavior, macro scope, and symbol visibility; order matters because some included sources depend on declarations from earlier ones.
