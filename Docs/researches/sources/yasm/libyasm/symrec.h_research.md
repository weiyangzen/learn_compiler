# Research: sources/yasm/libyasm/symrec.h

## Purpose

`symrec.h` declares the public symbol-table and symbol-record interface for libyasm.

## Important APIs/Data Structures

`yasm_sym_status` defines used, defined, valued, and not-in-table flags. `yasm_sym_vis` defines local, global, common, extern, and declared-local visibility. APIs cover symbol table creation/destruction/case sensitivity, symbol use/get/definition/declaration, traversal/iteration/finalization/printing, and symbol metadata accessors/mutators.

## Control Flow

Clients create a table, use names as expressions reference them, define labels/EQU/current-position/special symbols during parsing, declare visibility through directives, finalize after parsing to catch undefined symbols, and query symbol state during optimization or output.

## Dependencies

The header references `yasm_expr`, `yasm_bytecode`, `yasm_object`, `yasm_valparamhead`, `yasm_assoc_data_callback`, and `yasm_errwarns` types.

## Integration Points

This API is consumed by parser, directive, value, expression, relocation, object-format, and debug-format code. Associated data callbacks let object formats attach declaration-specific data without changing the core symbol struct.

## Risks

Most returned symbols are dependent pointers invalidated by `yasm_symtab_destroy()`. `YASM_SYM_EXTERN` and `YASM_SYM_COMMON` are documented as mutually exclusive, and callers must respect declaration rules. Common-size access returns a pointer to an expression pointer, not a direct expression.

## Test and Build Signals

Signals include duplicate-label diagnostics, extern/common/global handling, undefined-symbol finalization, correct EQU lookup, and object output showing expected symbol visibility and names.
