# Research: sources/valgrind/none/tests/ppc32/ldstrev.c

## Purpose

`ldstrev.c` tests byte-reversing PowerPC load/store instructions against normal indexed loads/stores. It exercises 16-bit and 32-bit big-endian-style forms (`lhzx`, `lwzx`, `sthx`, `stwx`) and byte-reversed forms (`lhbrx`, `lwbrx`, `sthbrx`, `stwbrx`).

## Important APIs and Data Structures

- `UInt` and `UShort` provide local unsigned integer aliases; only `UInt` is used by the test functions.
- `read16le`, `read16be`, `read32le`, and `read32be` return values loaded from a supplied address through inline assembly.
- `write16le`, `write16be`, `write32le`, and `write32be` store supplied values through inline assembly.
- All assembly operands use the `"b"` constraint so address operands cannot be allocated to `r0`, which would have special zero-register behavior in these indexed addressing forms.

## Control Flow

`main` initializes `foo` to `0x12345678`, prints the results of four load helper calls, then resets `foo` before each store helper and prints the modified word. Each helper contains a single load or store instruction with base register zero and the supplied pointer as the indexed address operand.

## Dependencies

- `<stdio.h>`.
- GCC inline assembly with PPC `"b"` register constraints.
- PPC assembler support for byte-reversed indexed load/store instructions.

## Integration Points

The executable integrates as a deterministic PPC load/store semantic test. It gives Valgrind a compact signal for endian-sensitive memory operations without relying on a larger harness.

## Risks

- Results depend on host PowerPC endianness and instruction semantics; this file is specifically for PPC tests.
- The comments on some load helpers say "Get half word" even for the 32-bit load path, which is harmless but misleading.
- The inline assembly memory clobbers are necessary; removing them could let the compiler reorder accesses around `foo`.
- The unused `UShort` alias is dead code and should not be mistaken for a tested API.

## Test and Build Signals

Successful execution prints eight lines beginning with `ld be16`, `ld le16`, `ld be32`, `ld le32`, `st be16`, `st le16`, `st be32`, and `st le32`. The byte-reversed forms should visibly swap byte order in the printed hexadecimal values.
