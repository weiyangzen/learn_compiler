# Research: sources/nasm/misc/xcrcgen.c

## Purpose
Generates a randomized 256-entry generalized CRC-style table, likely for experimenting with hash tables or CRC seed/table behavior.

## Important APIs/Data Structures
Functions are `get_random_byte`, `random_permute`, `xcrc_table`, and `main`. The output table is `uint64_t buf[256]`, built from eight random byte permutations.

## Control Flow
`get_random_byte` lazily opens `/dev/urandom` and reads one byte. `random_permute` Fisher-Yates shuffles byte values. `xcrc_table` concatenates eight independent permutations into each 64-bit entry. `main` prints one hex value per line.

## Dependencies
Requires POSIX `/dev/urandom`, `open`, `read`, and `unistd.h`; it also uses C integer/stdio headers.

## Integration Points
Not part of normal NASM runtime. It is a maintenance/experiment helper adjacent to CRC and perfect-hash generation tools.

## Risks
Non-portable to systems without `/dev/urandom`. The file lacks an explicit `string.h` include for `memset`, which can trigger compile diagnostics on strict C settings.

## Test/Build Signals
Compile and run should produce 256 lines of 16 hex digits. Reproducibility is intentionally absent because randomness is the input.
