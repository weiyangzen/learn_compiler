# Research: sources/nasm/test/avx2.asm

## Purpose

`avx2.asm` is a large AVX2 and AVX gather encoding corpus converted from GAS tests. It validates NASM's source syntax against explicit expected byte sequences for many integer, gather, broadcast, permutation, shift, blend, compare, pack/unpack, and arithmetic vector instructions.

## Important APIs/Data Structures

- `%macro testcase 2` can emit either raw expected bytes (`BIN`) or NASM source instructions (`SRC`).
- `bits 32` starts the file in 32-bit mode; later cases also include 64-bit addressing patterns inherited from the converted corpus.
- The fixture heavily uses `xmm`/`ymm` registers, vector-indexed gather addresses, `OWORD`/`YWORD` memory qualifiers, immediates, and both 32-bit and 64-bit base/index registers.
- Major families include `vgather*`, `vpgather*`, `vpmaskmov*`, `vperm*`, `vpsllv*`, `vpsrlv*`, `vpsravd`, `vbroadcast*`, `vpblendd`, `vinserti128`, and `vextracti128`.

## Control Flow

The file is a sequence of `testcase` macro calls. In source mode, each call emits one NASM instruction; in binary mode, it emits the corresponding expected bytes. This lets the harness compare assembled output against a known-good byte stream while keeping source and byte expectations adjacent.

## Dependencies

The test depends on NASM's preprocessor, AVX/AVX2 instruction tables, VEX encoding, gather-specific vector-index addressing, memory-size qualifiers, immediate encoding, and ModRM/SIB handling for both low and extended registers.

## Integration Points

It integrates with the NASM test framework through `BIN`/`SRC` configuration: one pass can produce expected bytes and another can assemble instructions. It is a high-coverage guard for instruction-table edits and GAS-to-NASM syntax conversion assumptions.

## Risks

The corpus is intentionally repetitive, so a duplicated line may be expected rather than accidental. The largest risks are subtle byte changes from prefix-bit handling, gather address validation, or memory-size inference that still allow assembly to succeed.

## Test/Build Signals

Success is clean assembly of the `SRC` path and byte-for-byte agreement with the `BIN` path or checked reference output. Failures typically appear as first-difference byte mismatches, invalid effective-address diagnostics, or operand-size errors in AVX2 memory forms.
