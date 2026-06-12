# Research: sources/pahole/tests/bin/Makefile

## Purpose
This makefile builds the small `test_bin` executable used by pahole BTF function tests. It provides a reproducible local binary with DWARF information and known function signatures.

## Important APIs/Data Structures
The only configurable variable is `CC=${CROSS_COMPILE}gcc`. Targets are `test_bin`, `clean`, and phony `clean`. The compile rule uses `$^` and emits `test_bin`.

## Control Flow
Running `make` builds `test_bin` from `test_bin.c` with `-Wall -Wextra -Werror -g`. Running `make clean` removes the executable.

## Dependencies
It depends on a GCC-compatible compiler, optionally prefixed by `CROSS_COMPILE`, and the adjacent `test_bin.c` source.

## Integration Points
`btf_functions.sh` calls `make -C ${tests_dir}/bin` before encoding and validating BTF output for corner cases involving packed structs passed on the stack.

## Risks
`-Werror` can turn compiler-version warning changes into test setup failures. Cross-compilation via `CROSS_COMPILE` may produce a binary that local `pahole` can inspect but not execute; this test only needs debug info, so that may be acceptable.

## Test/Build Signals
The signal is successful creation of `sources/pahole/tests/bin/test_bin` with debug info. `make -C sources/pahole/tests/bin clean` verifies cleanup.
