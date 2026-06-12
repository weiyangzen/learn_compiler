# Research: sources/yasm/libyasm/value.h

## Purpose
Declares the public value interface for expression finalization, copying, deletion, PC-relative marking, integer extraction, basic output, and debug printing.

## Important APIs/Data Structures
Important APIs match the implementation: initializer functions, `yasm_value_finalize_expr`, `yasm_value_finalize`, `yasm_value_get_intnum`, `yasm_value_output_basic`, and `yasm_value_print`. The `yasm_value` structure is defined in project core types and manipulated through these functions.

## Control Flow
The intended flow is parse-time initialization with an expression or symbol, post-parse finalization to split the expression, optional current-position relative marking, then either integer extraction or output using architecture callbacks.

## Dependencies
Depends on forward/project types for `yasm_value`, `yasm_expr`, `yasm_symrec`, `yasm_bytecode`, `yasm_intnum`, `yasm_arch`, and `FILE`.

## Integration Points
Integrates parser, bytecode, optimizer, architecture, and object-format layers by standardizing how expressions become relocatable/outputtable values.

## Risks
Risks include callers using initialized-but-not-finalized values for output, reusing expressions after ownership transfer, and confusing same-section PC-relative direct output with relocatable output requirements.

## Test/Build Signals
Build signal is successful header inclusion. Behavioral signals come from expression and relocation tests.
