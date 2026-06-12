# Research: sources/valgrind/helgrind/hg_basics.h

## Purpose
Common Helgrind definitions, namespace macro, allocation helper declarations, sanity helper, and command-line option declarations.

## Important APIs/Data Structures
Defines `HG_(str)` as a Valgrind namespace prefix, declares `HG_(zalloc)`, `HG_(free)`, `HG_(strdup)`, and inline `HG_(is_sane_ThreadId)`. Defines sanity-check event flags `SCE_THREADS`, `SCE_LOCKS`, `SCE_BIGRANGE`, `SCE_ACCESS`, `SCE_LAOG`, and threshold `SCE_BIGRANGE_T`. Declares all shared `clo_*` option globals.

## Control Flow
No runtime control flow beyond the inline thread-id check, which validates a core thread id against `VG_N_THREADS`.

## Dependencies
Depends on Valgrind basic types/macros being visible before inclusion.

## Integration Points
Included by most Helgrind implementation files to share the namespace convention, allocation helpers, and option state.

## Risks
Because this header exposes global option variables, cross-module behavior can become tightly coupled. New options must be defined in `hg_basics.c` and parsed elsewhere consistently.

## Test/Build Signals
Successful build confirms declarations match definitions. Runtime signals appear through option-sensitive behavior such as lock-order tracking, race address comparison, and history-level reporting.
