# Research: sources/valgrind/none/tests/ppc64/test_tm.c

## Purpose
Checks basic Hardware Transactional Memory execution through compiler builtins. It verifies that a transaction can begin, execute the success path, end, and return the expected value under Valgrind when HTM support is enabled.

## Important APIs/Data Structures
- `htm_begin(int r3, int r4)` is marked `noinline` and wraps `__builtin_tbegin`/`__builtin_tend`.
- The function returns `r3` if `tbegin` succeeds and `r4` if the transaction does not start.
- `main` calls `htm_begin(10, 20)` and prints the observed and expected values.

## Control Flow
When `SUPPORTS_HTM` is defined, `main` calls `htm_begin`. Inside `htm_begin`, a successful `__builtin_tbegin(0)` sets `ret` to the first argument and calls `__builtin_tend(0)`; failure sets `ret` to the second argument. The result is printed as `ret = ..., expected = 10`. Without HTM support, `main` prints `No HTM support.`

## Dependencies
- Gated by `SUPPORTS_HTM`.
- Requires a compiler exposing PPC transactional memory builtins.
- Relies on Valgrind and hardware/compiler environment support for `tbegin`/`tend` semantics.
- Uses only `<stdio.h>` for output.

## Integration Points
- Standalone Valgrind PPC64 test with expected output for HTM and non-HTM configurations.
- Pairs with `test_touch_tm.c`, which exercises recognition of a broader set of TM instructions without requiring full transactional behavior.

## Risks
- HTM availability varies by CPU, kernel, and compiler configuration, so build macros must accurately reflect the execution environment.
- Valgrind may model only part of TM behavior; this file intentionally tests a simple successful path.
- Transaction success can be affected by runtime conditions outside the source code if executed natively.

## Test/Build Signals
- Supported expected signal is `ret = 10, expected = 10`.
- Unsupported builds print `No HTM support.` and return zero.
- Sibling `.vgtest` and expected-output files define the regression result.
