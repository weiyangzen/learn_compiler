# Research: sources/valgrind/tests/platform_test

## Purpose
This shell helper checks whether the current Valgrind build supports a requested architecture/OS platform pair.

## Important APIs/Data Structures
The main data structure is the `all_platforms` shell string. It delegates architecture and OS checks to sibling `arch_test` and `os_test` programs.

## Control Flow
It validates two arguments, finds its own directory, runs `arch_test <arch>` and `os_test <os>`, exits 0 if both match, otherwise returns 1 if the pair is a known Valgrind platform and 2 if not known.

## Dependencies
Depends on POSIX shell, `dirname`, and built `arch_test`/`os_test` executables in the same directory.

## Integration Points
Used by regression tests as a combined platform predicate.

## Risks
The known-platform list must be manually updated when architectures or OS targets are added. OS version requirements are not passed through here.

## Test/Build Signals
Runtime exit code validates selection behavior; build signals come from successful compilation of the delegated probes.
