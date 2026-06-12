# Research: sources/rustc_codegen_gcc/tests/failing-ui-tests12.txt

## Purpose

This text file records secondary UI rustc tests that are currently excluded or expected to fail for the GCC backend.

## Important APIs and Data Structures

The data structure is a newline-separated list of rustc test paths. The listed scope includes asm, packed layouts, SIMD intrinsic pass tests, iterator overflow, async/coroutine size, target features, backtrace, and stable MIR print tests.

## Control Flow

A harness or triage workflow reads the paths, compares them with upstream test names, and suppresses or categorizes the matching tests. The file itself has no executable branches.

## Dependencies

It depends on path stability in the upstream rustc test suite and on the backend test scripts using the same relative path conventions.

## Integration Points

It integrates with backend triage by documenting outstanding gaps and giving developers a target list for reducing failures.

## Risks

Risks include stale entries after upstream renames, duplicate paths hiding progress, and broad failure buckets masking separate root causes.

## Test and Build Signals

The signal is movement in the list: removing an entry should correspond to a passing additional known UI failures test under the GCC backend, while new entries should be justified by reproducible failures.
