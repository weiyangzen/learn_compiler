# Research: sources/valgrind/none/tests/ppc32/filter_stderr

## Purpose

`filter_stderr` is the local stderr filter script for ppc32 none-tool tests. It delegates filtering to the parent directory's shared `filter_stderr` script.

## Important APIs and Data Structures

- The script uses `/bin/sh`.
- Its only command is `../filter_stderr`.
- There are no variables, functions, or local filtering rules.

## Control Flow

When invoked by the test harness, the script starts a shell and immediately executes the parent filter. Standard input, output, and error streams flow through the delegated script according to normal shell behavior.

## Dependencies

The script depends on the parent `../filter_stderr` existing and being executable or runnable by the shell. It also depends on being invoked with the ppc32 test directory as the working directory so the relative path resolves correctly.

## Integration Points

`Makefile.am` includes this script in `dist_noinst_SCRIPTS`, making it part of the distributed ppc32 test support files. Individual `.vgtest` files can use it to normalize Valgrind stderr for architecture-specific tests while sharing generic filtering behavior.

## Risks

The relative path is fragile if the harness changes working directory. Because the script has no local rules, any ppc32-specific stderr normalization must be implemented elsewhere or added explicitly. Missing execute permissions or a missing parent filter will break every test that uses this filter.

## Test and Build Signals

Build/distribution success is visible through Automake packaging this script. Runtime success is quiet stderr normalization through the parent filter. Failures show as shell errors such as `../filter_stderr: not found` or unfiltered stderr mismatches in ppc32 tests.
