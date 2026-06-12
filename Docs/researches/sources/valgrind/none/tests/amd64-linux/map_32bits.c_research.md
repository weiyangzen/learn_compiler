# Research: sources/valgrind/none/tests/amd64-linux/map_32bits.c

## Purpose
Tests Linux AMD64 `MAP_32BIT` mapping behavior under Valgrind and verifies recovery by mapping without `MAP_32BIT` after low address space exhaustion.

## Important APIs/Data Structures
Uses `mmap`, `PROT_READ`, `PROT_WRITE`, `MAP_PRIVATE`, `MAP_ANONYMOUS`, `MAP_32BIT`, `perror`, `fprintf`, and `exit`. It includes Valgrind's test wrapper `tests/sys_mman.h`.

## Control Flow
The program repeatedly maps 64 KiB anonymous private regions with `MAP_32BIT`. It records and prints the first successful mapping, loops until `mmap` fails, prints the last successful low mapping, then performs one anonymous mapping without `MAP_32BIT` and prints its success address.

## Dependencies
Depends on Linux-specific `MAP_32BIT`, AMD64 virtual-address layout, `mmap` semantics, and the Valgrind test `sys_mman` compatibility header.

## Integration Points
Built by `amd64-linux/Makefile.am` and paired with `map_32bits.vgtest` and filtered stderr expectations. It exercises Valgrind's address-space manager.

## Risks
The loop intentionally exhausts a mapping class and may be sensitive to kernel limits, address-space randomization, or Valgrind reservation layout. Actual addresses must be filtered.

## Test/Build Signals
Expected stderr includes normalized first, last, and retry mapping messages. Failure to get the first map or retry map exits nonzero with perror text.
