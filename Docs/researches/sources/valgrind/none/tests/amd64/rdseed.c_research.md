# Research: sources/valgrind/none/tests/amd64/rdseed.c

## Purpose
This test is the `rdseed` analogue of the `rdrand` test. It verifies that Valgrind can decode and execute `rdseed` in 64-, 32-, and 16-bit forms and that destination-width handling preserves the expected non-random high bits.

## Important APIs/Data Structures
`do_rdseed64()`, `do_rdseed32()`, and `do_rdseed16()` execute the instruction until CF reports success. `do_test()` collects ten outputs, asserts they are not all equal, and prints each value with the random portion masked out.

## Control Flow
`main()` invokes `do_test()` for each operand size. Each helper seeds `r11` with a known pattern, clears `r12`, executes `rdseed` into the selected subregister, stores the result and carry flag, and retries until carry is one.

## Dependencies
The file includes standard C headers and `tests/malloc.h`. It requires assembler support for `rdseed` and runtime support in the CPU or Valgrind instruction model.

## Integration Points
The amd64 test makefile distributes `rdseed.vgtest` and `rdseed.stdout.exp`, and builds `rdseed` only when the configured test gate enables RDSEED tests.

## Risks
`rdseed` is allowed to fail transiently, so the loop can spin under a broken implementation or depleted entropy source. Native execution on unsupported hardware would fault unless the harness skips it. The non-equality assertion is probabilistic.

## Test/Build Signals
The expected stdout contains only the masked, deterministic portions of the ten samples for each width. A decode failure, infinite retry, or unexpected high-bit overwrite is a strong regression signal.
