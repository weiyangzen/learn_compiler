# Research: sources/valgrind/none/tests/s390x/exrl.c

## Purpose
`exrl.c` tests the execute-relative-long instruction (`EXRL`) for MVC length modification and branch/link target behavior.

## Important APIs/Data Structures
The file uses global `buffer` and `target` strings. The instruction is emitted with `.insn ril,0xc60000000000,...` rather than relying on assembler mnemonic availability.

## Control Flow
`main` copies eleven bytes from `buffer` to `target` through `EXRL` targeting an inline `mvc` template, prints before/after states, then executes a branch/link target case and prints the computed offset.

## Dependencies
It depends on standard I/O and s390x inline assembly, especially `.insn ril` encoding for `EXRL`, `mvc`, `basr`, and `sgrk`.

## Integration Points
The test complements `ex.c` by covering the PC-relative execute form. It verifies Valgrind/VEX decode and target handling for execute-extensions.

## Risks
Manual `.insn` encoding must remain correct; a typo changes the tested instruction without compiler diagnostics. The offset output depends on exact assembler layout.

## Test/Build Signals
Successful execution prints deterministic buffer copy output and an offset line. Build requires an assembler accepting `.insn ril`.
