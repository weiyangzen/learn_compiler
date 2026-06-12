# Research: sources/valgrind/none/tests/s390x/ppno.c

## Purpose
`ppno.c` tests Perform Pseudorandom Number Operation support, focused on SHA-512 query and seed behavior.

## Important APIs/Data Structures
Global `block` holds the SHA-512 parameter block and `hash` holds generated hashes. Helpers include `print_sha512_block`, `print_sha512_hash`, `test_ppno_query`, `test_ppno_sha512_seed`, `test_ppno_sha512_gen`, and `test_ppno_sha512`.

## Control Flow
`main` first runs the query function and exits if basic PPNO functions are unsupported. It then runs the SHA-512 test wrapper, which currently performs seeding and returns before generation code.

## Dependencies
It depends on `vector.h` for `random_element`, `print_uint64_t`, and likely the `test` macro, plus standard I/O/bool/integer/string headers. It uses raw `.insn rre,0xb93c0000` PPNO encoding and fixed registers 0-3.

## Integration Points
This is a message-security-assist none-tool regression. It validates query bits and visible parameter-block state changes under Valgrind.

## Risks
The generation path is unreachable because `test_ppno_sha512` returns immediately after seeding. Random seed bytes make output depend on `vector.h`'s random source unless that helper is deterministic.

## Test/Build Signals
Successful query sees expected support bits. Runtime output includes `sha512_seed`, seed length, and current block state.
