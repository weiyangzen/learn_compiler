# Research: sources/valgrind/memcheck/tests/wmemcmp.c

## Purpose

`wmemcmp.c` is a minimal regression test for comparing a heap wide-character slice against a wide literal. It validates `wmemcmp()` behavior on an offset pointer.

## Important APIs/Data Structures

The program uses `malloc()` and `wmemcmp()`. The heap buffer stores the wide string `"-NAN 33"` manually, and the comparison checks `s + 1` against `L"NAN"` for three characters.

## Control Flow

`main()` allocates eight `wchar_t` slots, fills them one by one, and returns the boolean result of `wmemcmp(s + 1, L"NAN", 3) == 0`.

## Dependencies

It depends on standard allocation and wide-character comparison. The file intentionally does not free the allocation before returning, so leak expectations are controlled by the surrounding test harness.

## Integration Points

The test exercises Memcheck's handling of `wmemcmp()` with heap memory and literal memory. It is suitable for expected-exit-code or leak-output checks outside this source file.

## Risks

The return value is `1` on comparison success, which may be intentional for the test harness but is unusual for C tests. The intentional leak may require expected output normalization.

## Test/Build Signals

Build success requires `wchar.h`. Runtime success depends on the expected harness semantics for exit code and leak reporting, with no invalid memory access during `wmemcmp()`.
