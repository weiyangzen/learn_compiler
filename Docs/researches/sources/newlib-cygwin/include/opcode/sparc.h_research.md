# Research: sources/newlib-cygwin/include/opcode/sparc.h

## Purpose
`sparc.h` defines SPARC opcode table structures, architecture masks, instruction flags, hardware capability bits, operand grammar, encoding macros, and helper APIs for GAS, GDB, and binutils.

## Important APIs/Data Structures
`enum sparc_opcode_arch_val` lists V6, V7, V8, LEON, SPARClet, SPARClite, V9, V9A, V9B, and bad architecture values. `sparc_opcode_arch` maps names to supported-architecture masks, with `sparc_opcode_archs[]` and `sparc_opcode_lookup_arch`. Macros compute architecture masks, V9 status, supported masks, and conflicts.

`sparc_opcode` stores mnemonic, `match`, `lose`, operand argument string, flags, hardware capabilities, and architecture mask. Flags identify delayed branches, aliases, unconditional/conditional branches, JSR, floating instructions, floating branches, and preferred aliases. HWCAP constants mirror SPARC hardware capabilities. Encoding macros build OP/OP2/OP3/OPF/format fields, register fields, immediates, ASI, MEMBAR, annul, branch prediction, and fixed g0 fields. Extern APIs include opcode table/count and ASI/MEMBAR/prefetch/SPARClet coprocessor encode/decode helpers.

## Control Flow
Disassembly matches rows by requiring `match` bits and rejecting `lose` bits, then filters by architecture and hardware caps before formatting operands via the argument grammar. Assembly parses architecture names, detects conflicts, builds instructions with encoding macros, and encodes special operands through helper functions.

## Dependencies
The header includes `ansidecl.h`. It depends on `sparc-opc.c` for opcode table and architecture data, and comments require synchronized edits between the header and that source.

## Integration Points
It integrates SPARC GAS, GDB disassembly, architecture option parsing, V9 capability handling, VIS/crypto capability gating, special register/ASI/MEMBAR/prefetch encoding, and branch classification.

## Risks
Architecture enum values are indices into external tables, so reordering is ABI-breaking. HWCAP values must match external hardware capability definitions precisely. The operand grammar is large and includes special cases such as `set`/`setx`, aliases, branch prediction, and privileged registers. Header/source drift with `sparc-opc.c` is explicitly called out.

## Test/Build Signals
Signals include SPARC GAS/GDB/binutils builds, architecture lookup and conflict tests, HWCAP-gated instruction tests, ASI/MEMBAR/prefetch encode/decode round trips, and disassembly tests for aliases and delayed branches.
