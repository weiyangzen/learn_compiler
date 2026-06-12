# Research: sources/nasm/common/common.c

## Purpose
Provides small NASM/NDISASM shared helpers for global defaults, token names, and hinting-NOP classification.

## Important APIs/data structures
Defines global `struct globalopt globl`. Exports `reset_global_defaults`, `register_name`, `prefix_name`, and `is_hint_nop`. `prefix_name` contains a static prefix-name table that must match the enum in `include/nasm.h`.

## Control flow
`reset_global_defaults` assigns default bitness and addressing flags. `register_name` maps register tokens into `nasm_reg_names`. `prefix_name` first accepts register prefixes, then checks prefix enum range. `is_hint_nop` validates opcode width and tests known hinting NOP encodings.

## Dependencies
Includes `compiler.h`, `nasm.h`, `nasmlib.h`, and `insns.h` for global option structures, token ranges, register-name tables, and helpers.

## Integration points
Shared between assembler and disassembler paths. Scanner/parser code depends on `globl.dollarhex`; output and decode paths can use prefix/register names for diagnostics or formatting.

## Risks
The manual prefix table can drift from token enums. `globl` is process-global state and must be reset between passes or tools.

## Test/build signals
Tests should verify default global options, register/prefix naming coverage, and hinting-NOP true/false cases.
