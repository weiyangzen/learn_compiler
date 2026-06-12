# Research: sources/llvm-project/openmp/tools/archer/tests/ompt/ompt-signal.h

## Purpose

provide tiny busy-wait signaling helpers used by Archer tests to force interleavings.

## Important APIs and Data Structures

`OMPT_SIGNAL()` and `OMPT_WAIT()` macros/functions over shared integer counters and flush/atomic-style synchronization patterns. Declared functions/classes/tests include `ompt_signal`, `ompt_wait`. OpenMP pragmas include `omp atomic`, `omp atomic read`.

## Control Flow

Tests increment signal variables at selected points and wait for counters to reach expected values, making a desired task/thread order reproducible enough for FileCheck race tests.

## Dependencies

Includes: `<windows.h>`, `<unistd.h>`. Defines/macros: `delay`, `delay`, `OMPT_SIGNAL`, `OMPT_WAIT`.

## Integration Points

Included by multiple Archer task/race tests to create deterministic interleavings.

## Risks

Busy-wait signaling can spin forever if a test misses a signal or the expected counter value is wrong. It is a test helper rather than production synchronization.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context. The surrounding Archer suite generally depends on TSan-capable builds.
