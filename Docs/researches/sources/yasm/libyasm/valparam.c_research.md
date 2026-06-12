# Research: sources/yasm/libyasm/valparam.c

## Purpose
Implements value/parameter pair creation, ownership, conversion, directive dispatch checks, directive helper matching, and standard helper callbacks.

## Important APIs/Data Structures
Important APIs are `yasm_call_directive`, `yasm_vp_create_id/string/expr`, `yasm_vp_expr`, `yasm_vp_string`, `yasm_vp_id`, `yasm_vps_create/delete/destroy/print`, `yasm_dir_helper`, and helper callbacks for flag, expr, intnum, string, and warning handling. Data structures are `yasm_valparam`, `yasm_valparamhead`, `yasm_directive`, and `yasm_dir_help` from the header.

## Control Flow
`yasm_call_directive` validates required arguments and first-argument ID constraints before invoking a directive handler. Valparam constructors allocate and tag owned data. Conversion functions expose params as expressions, strings, or identifiers. List deletion walks an STAILQ and frees by type. `yasm_dir_helper` iterates from a first valparam, matches qualifiers against a help table, calls the matched helper or catch-all callback, and reports whether anything matched.

## Dependencies
Depends on `util.h`, `libyasm-stdint.h`, `coretype.h`, `valparam.h`, `errwarn.h`, `intnum.h`, `expr.h`, `symrec.h`, and `section.h`.

## Integration Points
Integrates parser-produced directive arguments with object, symbol-table, expression, warning, and directive-specific option code.

## Risks
Risks include ownership mistakes when callers pass kept pointers, duplicate helper assignment overwriting previous values, exact string matching for qualifiers, and assuming `obj` is a `yasm_object` for expression/int helpers.

## Test/Build Signals
Build signal is compiling into libyasm. Behavioral signals come from directive parsing tests that expect correct qualifier matching, conversion diagnostics, and cleanup without leaks.
