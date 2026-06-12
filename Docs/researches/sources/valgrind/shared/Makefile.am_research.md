# Research: sources/valgrind/shared/Makefile.am

## Purpose
This Automake fragment ensures the shared Valgrind source `vg_replace_strmem.c` is included in distribution archives even though this directory is not building a local program in this file.

## Important APIs/Data Structures
The only public build variable here is `EXTRA_DIST`, containing `vg_replace_strmem.c`. There are no functions or runtime data structures.

## Control Flow
Automake reads the assignment during `make dist` generation and adds the replacement string/memory implementation to the packaged source set.

## Dependencies
Depends on Automake's `EXTRA_DIST` semantics and on the adjacent `vg_replace_strmem.c` file existing at distribution time.

## Integration Points
Integrates with the top-level Valgrind Automake distribution process. It is the packaging hook for the shared replacement implementation used by multiple tools.

## Risks
If new files are added under `shared/` and not listed, release tarballs may miss them. If `vg_replace_strmem.c` is renamed without updating this file, `make dist` will fail or ship stale metadata.

## Test/Build Signals
The signal is `make dist` or `make distcheck`: either should include and validate the listed source. No standalone test target is defined here.
