# Research: sources/valgrind/memcheck/tests/leak-autofreepool.c

## Purpose
- Memcheck leak-classification regression source for `leak-autofreepool`, constructing allocation graphs with intentional reachability patterns.
- File type: C test source; approximate size: 376 lines.

## Important APIs/Data Structures
- Headers: `time.h`, `stdlib.h`, `stdint.h`, `assert.h`, `string.h`, `stdio.h`, `../memcheck.h`.
- Functions/entry points: `create_meta_pool`, `create_plain_pool`, `set_flags`, `GenerateNoisyBit`, `CheckNoiseContents`, `main`.
- Macros/constants: `N`, `POOL_BLOCK_SIZE`, `NOISE_SIZE`, `tprintf`.
- Data structures: `pool`, `cell`.
- External APIs exercised: `access`, `malloc`, `free`, `VALGRIND_*`.

## Control Flow
- `main` drives the test setup, invokes the target libc/kernel operation, checks return values or diagnostics, and exits with testsuite-visible status.
- Notable flow features: iterates over cases or buffers; branches on syscall return values.

## Dependencies
- system/local headers: `time.h`, `stdlib.h`, `stdint.h`, `assert.h`, `string.h`, `stdio.h`, `../memcheck.h`.
- Valgrind public client-request headers/macros.

## Integration Points
- shared Memcheck regression directory.
- Integrated as a small executable whose behavior is observed under Memcheck by the testsuite harness.

## Risks
- allocator diagnostics are sensitive to Memcheck wrapper semantics and compiler/runtime changes.

## Test/Build Signals
- compiled as a standalone Memcheck regression executable by the testsuite.
- contains Valgrind client requests or runtime checks.
- uses assertions as local pass/fail guards.
- emits stdout that may be compared against expected output.
- expected-output and `.vgtest` files are intentionally not analyzed for this work item.
