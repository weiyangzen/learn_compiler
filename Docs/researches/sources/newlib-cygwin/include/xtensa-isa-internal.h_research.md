# Research: sources/newlib-cygwin/include/xtensa-isa-internal.h

## Purpose
Defines internal data structures and function pointer types backing the configurable Xtensa ISA library.

## Important APIs/Data Structures
Function pointer typedefs encode/decode formats, slots, opcodes, fields, immediates, relocations, and lengths. Internal structs represent formats, slots, operands, argument classes, opcodes, regfiles, interfaces, functional units, states, sysregs, lookup entries, and the aggregate `xtensa_isa_internal`. Externs expose name comparison and ISA error state.

## Control Flow
Public API calls from `xtensa-isa.h` use `xtensa_isa_internal` tables to look up names, decode formats/opcodes, encode fields, transform operands, perform relocations, and query architectural metadata.

## Dependencies
Requires public Xtensa types such as `xtensa_insnbuf`, `uint32`, `xtensa_regfile`, and `xtensa_isa_status`, normally from `xtensa-isa.h`.

## Integration Points
Used by the Xtensa ISA library implementation and generated ISA data. It is the bridge between static generated tables and public query/encode/decode APIs.

## Risks
This is internal ABI and tightly coupled to generated tables. Array sizes are documented by adjacent count fields; misuse causes out-of-bounds table access. Sysreg table assumptions mention only 256 registers per kind.

## Test/Build Signals
Tests should cover lookup tables, opcode/format encode-decode round trips, relocation hooks, generated table consistency, and error-state reporting.
