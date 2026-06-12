# Research: sources/make/tests/mkshadow

## Purpose
Creates a shadow GNU Make test directory by symlinking selected test-suite files into a destination directory.

## Important APIs/Data Structures
The script accepts one argument, `destdir`, validates it, validates the current directory by requiring `run_make_tests`, then iterates over visible entries and creates symbolic links in the destination. The public interface is the shell command `mkshadow <destdir>`.

## Control Flow
Control flow is argument validation, destination-directory validation, current-directory validation, then a loop over source entries that skips generated or unsuitable names and links the rest into the destination.

## Dependencies
Depends on POSIX `/bin/sh`, `ln -s`, `test`, shell globbing, and the tests directory layout.

## Integration Points
Integrates with out-of-tree or local-disk testing by letting a developer run the same test suite from a lightweight shadow directory.

## Risks
Risks include platforms without symlink support, stale links if source files move, accidental invocation outside the tests directory, and destination contents that conflict with link names.

## Test/Build Signals
Build/test signal is successful creation of a destination that can run `run_make_tests`; failures surface as usage or directory validation errors.
