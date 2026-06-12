# Research: sources/valgrind/solaris/Makefile.am

## Purpose
This Solaris Automake fragment packages Solaris-specific Valgrind support files and marks the package-building helper as a distributed non-installed script.

## Important APIs/Data Structures
Key build variables are `dist_noinst_SCRIPTS = build_solaris_package` and `EXTRA_DIST` containing `gdb-sol-thread.patch`, `valgrind.p5m`, and `vgpreload-solaris.mapfile`.

## Control Flow
Automake collects the script and extra files during distribution creation. Nothing in this file executes the package build directly.

## Dependencies
Depends on Automake and on the listed Solaris files being present beside this make fragment.

## Integration Points
Integrates with Valgrind source distribution and Solaris packaging workflows. `build_solaris_package` uses `valgrind.p5m`, so this file keeps both script and manifest available in release archives.

## Risks
Missing entries can produce incomplete Solaris source tarballs. Stale entries can fail `make distcheck`. Tabs or whitespace are not semantically important here except as Automake parsing input.

## Test/Build Signals
`make dist` and `make distcheck` are the primary build signals; Solaris package builds are the downstream functional validation.
