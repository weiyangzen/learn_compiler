# Research: sources/valgrind/none/tests/amd64/rdrand.c

## Purpose
This test validates basic Valgrind decode/execution support for the amd64 `rdrand` instruction in 64-, 32-, and 16-bit destination forms. Because the instruction is intentionally random, the test checks liveness and destination-width effects rather than exact random values.

## Important APIs/Data Structures
`do_rdrand64()`, `do_rdrand32()`, and `do_rdrand16()` loop until carry is set, returning the generated value. `do_test()` samples ten values from one generator, asserts that they are not all identical, and masks away the random bits before printing the deterministic high bits.

## Control Flow
`main()` calls `do_test()` for each destination width with a mask describing which bits are random. Each generator initializes `r11` to `0x5555...`, runs `rdrand`, captures CF with `setc`, and returns only after success.

## Dependencies
The file includes standard headers and `tests/malloc.h`, though allocation is not used directly. It requires an assembler and CPU or Valgrind model supporting `rdrand`.

## Integration Points
The amd64 `Makefile.am` distributes `rdrand.vgtest` and `rdrand.stdout.exp`, and conditionally adds `rdrand` to `check_PROGRAMS` behind the `BUILD_RDRAND_TESTS` gate.

## Risks
On hardware without `rdrand`, direct native execution would fail unless the harness skips it. The retry loop can spin if CF never becomes set. The all-same assertion is probabilistic, though the false-failure probability is intentionally negligible.

## Test/Build Signals
Successful output prints deterministic masked values: all zero for 64-bit results and preserved high `0x5555...` portions for narrower destination forms.
