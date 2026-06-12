# Research: sources/nasm/test/avx512cd.asm

## Purpose

`avx512cd.asm` is an AVX-512 Conflict Detection encoding test converted from GAS. It validates NASM output against explicit byte sequences for conflict, leading-zero-count, test-mask, and mask-broadcast operations in 64-bit mode.

## Important APIs/Data Structures

- Test metadata declares `avx512cd` with `-fbin -oavx512cd.bin -O0 -DSRC`.
- `%macro testcase 2` emits expected bytes under `BIN` or source instructions under `SRC`.
- `bits 64` enables zmm/k-register long-mode syntax.
- Main instruction families include `vpconflictd/q`, `vplzcntd/q`, `vptestnmd/q`, `vpbroadcastmw2d`, and `vpbroadcastmb2q`.

## Control Flow

The file is a linear list of `testcase` invocations. Each case pairs a byte literal with one NASM instruction, covering unmasked, masked, zeroing, register, memory, broadcast, positive displacement, and negative displacement variants.

## Dependencies

It depends on the NASM preprocessor, AVX-512CD instruction tables, EVEX prefix encoding, opmask register handling, zmm memory sizing, broadcast semantics, and compressed displacement calculation.

## Integration Points

The fixture integrates with binary-output tests: the same source can be assembled in `SRC` mode and compared to byte expectations from `BIN` mode. The comments identify the GAS source lineage and conversion path through `gas2nasm.py`.

## Risks

Compressed displacement boundaries are heavily represented and easy to regress. Because every source line has an expected byte sequence, changing syntax without updating bytes can produce false failures, while accepting a wrong EVEX bit can produce silent semantic drift unless byte comparison runs.

## Test/Build Signals

The primary signal is successful generation of `avx512cd.bin` and byte-for-byte agreement with the expected encodings. Diagnostics around opmask, broadcast, or zmm memory operands indicate instruction-table or matcher regressions.
