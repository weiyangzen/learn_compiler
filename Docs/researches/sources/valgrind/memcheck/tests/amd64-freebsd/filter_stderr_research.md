# Research: sources/valgrind/memcheck/tests/amd64-freebsd/filter_stderr

## Purpose
Directory-local wrapper that delegates stderr normalization to the parent Memcheck test filter.

## Important APIs/Data Structures
Single shell entry point invoking `../filter_stderr "$@"` or `./filter_stderr` in the amd64-local chain. It has no persistent data structures.

## Control Flow
The script forwards all arguments to the shared filter and streams normalized output back to the harness.

## Dependencies
Depends on `/bin/sh` and the parent `filter_stderr` script.

## Integration Points
Allows `.vgtest` files in this directory to name a local filter while reusing common normalization logic.

## Risks
If the relative path changes, all tests using this wrapper lose stderr normalization. Because it is tiny, executable bit and packaging are the main maintenance risks.

## Test/Build Signals
Signal is successful use as a `dist_noinst_SCRIPTS` entry and expected stderr matching through the delegated filter.
