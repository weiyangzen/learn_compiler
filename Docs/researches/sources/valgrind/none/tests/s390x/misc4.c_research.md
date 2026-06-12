# Research: sources/valgrind/none/tests/s390x/misc4.c

## Purpose
`misc4.c` tests miscellaneous-instruction-extension 4 operations: count leading/trailing zeros, bit extract/deposit, and load indexed address variants.

## Important APIs/Data Structures
Macro-generated helpers cover `clzg`, `ctzg`, `bextg`, `bdepg`, and load-indexed forms `lxab`, `lxah`, `lxaf`, `lxag`, `lxaq`, plus logical-load variants `llxab` through `llxaq`.

## Control Flow
`main` calls `test_all_count`, `test_all_bitx`, and `test_all_load_indexed`. Each family emits manually encoded `.insn` instructions over edge-value inputs, displacement extremes, and zero/nonzero base/index combinations.

## Dependencies
It depends on standard I/O and s390x `.insn` support for RRE, RRF, and RXY formats.

## Integration Points
This is a standalone none-tool regression for newer z/Architecture integer/address operations.

## Risks
The load-indexed address tests intentionally use extreme signed 20-bit displacements; expected output depends on correct sign extension and address arithmetic without actual memory access.

## Test/Build Signals
Successful execution prints deterministic rows under each mnemonic. Build requires assembler support for raw `.insn` format encodings.
