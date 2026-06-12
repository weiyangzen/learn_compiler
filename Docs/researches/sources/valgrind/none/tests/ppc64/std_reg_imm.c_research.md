# Research: sources/valgrind/none/tests/ppc64/std_reg_imm.c

## Purpose
`std_reg_imm.c` is a focused regression test for a historical VEX ppc64 instruction-selection bug. The bug replaced an indexed store sequence with an immediate-offset `std` using an offset not encodable by `std`, causing the assembler to silently drop low offset bits and store at the wrong address.

## Important APIs/data structures
The packed struct `T` contains two bytes before an eight-byte `w64` field and six bytes after it, forcing the 64-bit field to live at offset 2. `foo` emits `stdx %0,%1,%2` with operands for the 64-bit value, base pointer, and an index register initialized by the inline-assembly input `"b"(2)`. `main` allocates and inspects raw bytes through an `unsigned char *`.

## Control flow
`main` asserts that `sizeof(T) == 16`, allocates a zeroed instance with `calloc`, and verifies that the allocation is 8-byte aligned. It calls `foo(t, 0x1122334455667788)`, which stores eight bytes at base-plus-index 2. Finally it prints all 16 bytes, using `..` for zeros and two hex digits for nonzero bytes. Correct behavior shows the eight stored bytes starting after the two leading zero bytes.

## Dependencies
The source depends on ppc64 inline assembly for `stdx`, GNU C packed-struct attributes, standard allocation, and host endianness for the byte order printed by the store. It uses standard `assert`, `stdio`, and `stdlib`.

## Integration points
This executable integrates with the Valgrind ppc64 none tests to verify that VEX preserves indexed-store semantics instead of selecting an immediate store with an invalid displacement. Its expected stdout encodes the exact byte placement and therefore catches stores at offset 0 instead of offset 2.

## Risks
The test relies on allocator alignment being at least 8 bytes; the assert makes that explicit. The inline assembly intentionally uses a constant index passed through a register constraint to reproduce the optimizer case. Changing it to a normal C assignment or immediate store would weaken the regression. Output is endian-sensitive, so expected files may differ between big- and little-endian ppc64 configurations.

## Test/build signals
Build success requires ppc64 assembler support for `stdx`. Runtime success is a single 16-byte line with the nonzero eight-byte word at the misaligned offset. Assertion failures indicate unexpected packing, allocation, or alignment assumptions; shifted output indicates a VEX/assembler instruction-selection regression.
