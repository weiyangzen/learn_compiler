# Research: sources/valgrind/gdbserver_tests/solaris/Makefile.am

## Purpose
Automake manifest for Solaris-specific gdbserver tests.

## Important APIs/Data Structures
Includes shared tool-test rules, distributes `filter_stderr`, and lists Solaris-specific `nlcontrolc` expected and gdb/vgtest files in `EXTRA_DIST`.

## Control Flow
When the parent makefile includes the Solaris subdir, automake makes the local filter and expected test artifacts available for regression runs.

## Dependencies
Depends on Valgrind tool-test make infrastructure and Solaris platform selection from the parent directory.

## Integration Points
Provides Solaris-only expected outputs and filtering for the `nlcontrolc` gdbserver test.

## Risks
If Solaris output changes without updating these expected files, only the Solaris subdir will fail. The file has no fixture binaries of its own.

## Test/Build Signals
Healthy signal is inclusion only on Solaris and successful comparison of `nlcontrolc` expected outputs.
