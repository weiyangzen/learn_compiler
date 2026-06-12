# Research: sources/valgrind/memcheck/tests/solaris/filter_name_service_door

## Purpose
`sources/valgrind/memcheck/tests/solaris/filter_name_service_door` is a focused Valgrind Memcheck test artifact for shell filter that normalizes nscd door paths from `/system/volatile` and `/var/run` before common filtering. It belongs to the listed subset and should be understood as regression coverage rather than reusable application code.

## Important APIs/Data Structures
The important local interfaces and data structures are POSIX shell, pipeline stdin, `sed` where present, delegated `filter_stderr`, and preserved argument vector. These names define the test surface that Memcheck, the compiler, or the platform ABI must preserve for the expected diagnostics to remain meaningful.

## Control Flow
The control flow reads Valgrind stderr from stdin, applies local substitutions if any, forwards to the shared filter, and returns the final filter status. The file keeps the scenario compact so that a failure usually points at the relevant Memcheck wrapper, instruction semantic, signal path, or build rule.

## Dependencies
The file depends on `/bin/sh`, standard shell utilities used in the script, and the relative paths assumed by the Memcheck test harness. Its behavior is intentionally narrow and uses no project-wide state outside the listed filter or sysctl command.

## Integration Points
The integration point is the testsuite normalization or gating layer: this file shapes whether a test runs or how Valgrind stderr is compared without changing the tested binary.

## Risks
Risk is mostly path and text-pattern drift. If the harness working directory, shared filter interface, sysctl name, or Valgrind diagnostic wording changes, the script can stop normalizing the intended variation.

## Test/Build Signals
Useful signals are executable script availability, the expected exit status, and filtered stderr that still matches the associated `.exp` file while preserving real diagnostics.
