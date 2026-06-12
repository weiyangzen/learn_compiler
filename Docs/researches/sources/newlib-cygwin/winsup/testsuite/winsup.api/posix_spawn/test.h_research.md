# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/posix_spawn/test.h

## Purpose
Shared assertion and error-reporting helper header for the `posix_spawn` tests.

## Important APIs/Data Structures
This file is mainly declarative helper code; its interface is the macros or build declarations it exports to peer tests.

## Control Flow
This file has no standalone runtime path; tests include it before their own `main` functions.
Its macros wrap expressions, report file/line failures, and terminate the test when an expected result is not observed.

## Dependencies
System includes: `<errno.h>`, `<error.h>`, `<signal.h>`, `<sys/wait.h>`.
Important defines/macros visible here: `_POSIX_SPAWN_TEST_H_`, `_GNU_SOURCE`, `negError`, `nullError`, `sigError`, `errCodeExpected`, `errCode`, `exitStatus`, `testAssertMsg`, `testAssert`, `MYSELF`.

## Integration Points
Shares `posix_spawn/test.h`; several tests spawn `/proc/self/exe` or a companion helper to validate post-spawn state.

## Risks
Spawn tests depend on exact errno/status propagation and on helper programs being built and found at expected paths.

## Test/Build Signals
Child status is part of the signal: the parent expects normal exit and specific status or pid values.
Spawn tests report file/line errors through `error_at_line` helpers and require child exit status zero except for expected-error probes.
