# Research: sources/valgrind/none/tests/solaris/mmap_noreserve.c

## Purpose
Exercises Solaris handling of `MAP_NORESERVE` mappings, shared-object loads, and fork inheritance where some mappings appear in `/proc/self/rmap` before `/proc/self/xmap`.

## Important APIs/Data Structures
`mmap`, `MAP_NORESERVE`, `MAP_ANON`, `dlopen`, `fork`, `waitpid`, and wait-status macros are central. `do_map` and `do_dlopen` are the local helper APIs.

## Control Flow
The parent alternates reserved and no-reserve mappings with several `dlopen` calls, forks, the child creates more mappings and prints `CHILD: PASSED`, and the parent reports `PASSED` only if the child exits cleanly.

## Dependencies
Depends on Solaris mapping semantics, dynamic loader availability for `libm.so`, `liby.so`, `libz.so`, and child-side `libw.so`, plus `<sys/mman.h>` and libdl.

## Integration Points
Integrates with Valgrind address-space and proc-map simulation for Solaris. It checks that lazily materialized no-reserve mappings do not confuse child process setup.

## Risks
Library names and Solaris-specific no-reserve behavior make the test non-portable. The `mmap` failure check compares against `NULL`, not `MAP_FAILED`, so unexpected address zero behavior would be ambiguous.

## Test/Build Signals
Expected stdout contains child and parent pass markers. Build requires dynamic loading support and fork/wait APIs.
