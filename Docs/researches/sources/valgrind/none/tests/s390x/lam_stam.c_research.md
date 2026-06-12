# Research: sources/valgrind/none/tests/s390x/lam_stam.c

## Purpose
`lam_stam.c` tests loading and storing access registers with `LAM` and `STAM`.

## Important APIs/Data Structures
It uses global `input` and `output` character arrays sized to hold access-register words. `main` performs the entire test.

## Control Flow
The inline assembly loads access registers from `input` and stores them into `output`, then the program writes or prints the resulting bytes. The test is designed to expose whether access-register transfer is implemented and stable.

## Dependencies
It includes standard I/O and unistd headers and depends on s390x access-register instructions.

## Integration Points
This is a standalone none-tool regression for access-register state handling.

## Risks
Access-register behavior may require privileged or architecture-specific handling in the emulator. Output is byte-oriented and sensitive to endian/layout assumptions.

## Test/Build Signals
Successful execution produces a deterministic copy of access-register-backed data. Build requires assembler acceptance of `lam`/`stam` instructions.
