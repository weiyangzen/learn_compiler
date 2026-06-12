# Research: sources/valgrind/none/tests/amd64-linux/cet_nops_fs.c

## Purpose
Exercises AMD64 Linux decoding/execution of CET-style no-op byte sequences with the FS segment prefix.

## Important APIs/Data Structures
The program is a single `main` with `printf`, `fflush`, and a generated-style inline assembly stream. It uses FS prefix `0x64` with optional `0x66`, `0xf2`, and `0xf3` prefixes over opcode families `0f 19`, `0f 1d`, `0f 1e`, and `0f 1f`.

## Control Flow
The program prints `start testing FS prefix ..`, executes all emitted byte sequences in order, then prints `done` and returns zero.

## Dependencies
Depends on Linux AMD64, compiler inline assembly byte support, CPU acceptance of the tested NOP/CET encodings, and Valgrind/VEX instruction decoding.

## Integration Points
Built by `amd64-linux/Makefile.am` and compared with `cet_nops_fs.stdout.exp` under the Nulgrind regression harness.

## Risks
The byte stream is large and repetitive, so coverage is hard to audit manually. Host CPU or Valgrind decoder differences can appear as illegal-instruction or decode failures.

## Test/Build Signals
Expected output is the start line and `done`. Any crash, SIGILL, or Valgrind decode error indicates a failure in instruction handling.
