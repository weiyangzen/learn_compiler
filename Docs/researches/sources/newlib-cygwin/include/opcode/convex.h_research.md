# Research: sources/newlib-cygwin/include/opcode/convex.h

## Purpose

`convex.h` provides Convex instruction disassembly tables. It maps opcode fields to operand formats, register-name groups, base mnemonic names, and suffix strings for the Convex disassembler.

## Important APIs and Data Structures

- Format constants such as `xxx`, `rrr`, `rr`, `rxr`, `r`, `nops`, `nr`, `pcrel`, `lr`, `rxl`, `rlr`, `rrl`, `iml`, `imr`, `a1r`, `a1l`, `a2r`, `a2l`, `a3`, `a4`, and `a5` classify operand layouts.
- Register and special-register group constants include `V`, `S`, `VM`, `A`, `VL`, `VS`, `VLS`, `PSW`, `PC`, `ITR`, `VV`, `ITSR`, `TOC`, `CIR`, `TTR`, `VMU`, `VML`, `ICR`, `TCPU`, `CPUID`, and `TID`.
- `op[]` maps register group indexes to compact null-separated register name strings.
- `format0` through `format7`, `formatx`, `format1a`, `format1b`, and extended `e0_*` and `e1_*` format tables hold `struct formstr` entries that associate opcode subfields with mnemonic/suffix indexes and operand format/group selectors.
- `lop[]` maps mnemonic indexes to base instruction names.
- `rop[]` maps suffix indexes to suffix strings such as type, size, and condition variants.

## Control Flow

The disassembler decodes instruction bits to select one of the format tables, then uses a `struct formstr` entry to determine the base mnemonic index, suffix index, operand layout, and operand register groups. It prints the base name from `lop[]`, appends a suffix from `rop[]`, and formats operands using the layout and register group constants. Extended tables prefixed with `e0_` and `e1_` provide alternate decode spaces.

## Dependencies

The header assumes `struct formstr` is declared by the including disassembler code before inclusion. It is otherwise table data and preprocessor constants. The `PC` macro is only defined when not already present to avoid dependency-generation conflicts.

## Integration Points

This file is directly tied to Convex GDB disassembly. It supplies static decode data rather than executable helpers, and the includer owns the actual bit extraction, table selection, and output formatting logic.

## Risks

The header defines non-`static` arrays in a header, so it should be included in only the intended translation unit or it can create duplicate definitions. The compact null-separated register strings require consumers to index carefully. Table indexes must stay aligned with `lop[]` and `rop[]`; changing mnemonic or suffix ordering changes disassembly output.

## Test and Build Signals

Signals include successful compilation with a compatible `struct formstr`, no duplicate-definition link errors, correct decode-table selection for base and extended opcode spaces, stable mnemonic/suffix rendering from `lop[]` and `rop[]`, and disassembly tests that cover each operand layout class and register group.
