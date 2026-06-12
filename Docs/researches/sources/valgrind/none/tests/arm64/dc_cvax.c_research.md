# Research: sources/valgrind/none/tests/arm64/dc_cvax.c

## Purpose
This ARM64 test exercises data-cache maintenance instructions, including clean-by-VA, clean-to-PoU, clean/invalidate, optional clean-to-PoP encodings, and zero-by-VA. It checks that Valgrind can decode or safely model these system instructions without corrupting observable memory.

## Important APIs/Data Structures
- `main(void)` is the only function.
- `char buf[64] __attribute__((aligned(64)))` supplies a cache-line-aligned buffer for cache maintenance operations.
- `check_dc_zva` captures `dczid_el0`, which reports `dc zva` availability and block size.
- `check_dc_cvap` captures `id_aa64isar1_el1`, which is used to gate optional `dc cvap`-style instruction encodings.
- `posix_memalign` allocates a buffer aligned to the runtime `dc zva` block size.

## Control Flow
The program initializes the aligned stack buffer, reads `dczid_el0`, executes `dc cvac` and `dc cvau`, then reads `id_aa64isar1_el1`. If the reported feature bits indicate support, it emits the raw `.inst 0xd50b7c28` instruction after placing an address in `x8`. It then executes `dc civac`. If `dc zva` is not prohibited, it computes the block size, allocates an aligned buffer, executes `dc zva`, asserts that the first and last bytes were zeroed, and frees the buffer.

## Dependencies
- Standard headers: `<assert.h>`, `<string.h>`, `<stdlib.h>`, and `<stdio.h>`.
- AArch64 system-register access and cache-maintenance instruction support.
- POSIX `posix_memalign`.

## Integration Points
This test integrates with Valgrind's ARM64 system-instruction handling. The important observable behavior is not a printed trace but successful completion, especially for `dc zva`, where memory zeroing is asserted at the boundaries of the architecture-reported block size.

## Risks
- Reading `id_aa64isar1_el1` from EL0 may be environment-sensitive; the test assumes the platform or Valgrind setup permits the access pattern used here.
- The `.inst` raw opcode is opaque to the compiler and reviewers, so feature gating must remain accurate.
- `dc zva` block size computation depends on the low bits of `dczid_el0`; incorrect emulation can lead to misaligned allocation assumptions or failed boundary assertions.

## Test/Build Signals
The build signal is successful AArch64 compilation of system-register inline assembly. Runtime success is process exit code 0, with no failed assertions, no `posix_memalign` failure, and no Valgrind illegal-instruction or unimplemented-instruction report.
