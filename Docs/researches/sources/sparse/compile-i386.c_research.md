# Research: sources/sparse/compile-i386.c

## Purpose

`compile-i386.c` is a direct, experimental i386 backend for Sparse parse/evaluation output. It walks `struct symbol`, `struct statement`, and `struct expression` trees and emits textual assembly-like output to `stdout`. The file advertises itself as a "silly x86 backend" and its leading TODO list makes clear that this is not a complete production backend.

## Important APIs/Data Structures

- Public entry points exported through `compile.h`: `emit_unit_begin()`, `emit_unit_end()`, and `emit_one_symbol()`.
- `struct function` stores per-function emission state: stack size, pseudo slots, atom lists, string literals, current loop stack, argument storage, and the return label.
- `struct storage` models operands as pseudo stack slots, arguments, symbols, registers, constants, numeric labels, and symbol-backed labels.
- `struct reg_info`, `hardreg_storage_table`, and `regs_in_use` implement a small hard-register allocator with alias tracking for 8-, 16-, 32-, and 64-bit i386 register views.
- `struct atom` and `struct textbuf` buffer emitted instructions, text, and string literals before final output.

## Control Flow

Compilation starts through `emit_one_symbol()`, which delegates to `x86_symbol()`. `x86_symbol()` classifies the symbol base type and emits data objects, arrays, structs/unions, or function bodies. Function code generation uses `emit_func_pre()` to initialize `current_func`, traverses statements with `x86_statement()`, then uses `emit_func_post()` to print prologue, buffered instructions, epilogue, and cleanup.

Expression emission is centered on `x86_expression()`. It dispatches to helpers for calls, assignment, comparisons, binops, pre/post operators, casts, values, strings, initializers, conditional/select expressions, statement expressions, and labels. Statement emission covers returns, declarations, compound statements, if/switch/case, loops, labels, goto/break/continue, and placeholder asm handling.

## Dependencies

This file includes standard C headers plus Sparse headers: `lib.h`, `allocate.h`, `token.h`, `parse.h`, `symbol.h`, `scope.h`, `expression.h`, `target.h`, `compile.h`, and `bitmap.h`. It relies on parser/evaluator AST types, target size globals such as `bits_in_pointer`, symbol modifiers, string and ident rendering helpers, ptr-list macros, and bitmap register utilities.

## Integration Points

- `compile.c` calls `emit_unit_begin()`, `emit_one_symbol()`, and `emit_unit_end()` after parsing and expanding symbols.
- The backend expects expressions to have valid `ctype` from the semantic evaluation phase.
- Symbol-private storage is attached through `sym->aux`; function arguments are assigned `STOR_ARG` storage in `emit_func_pre()`.
- Global no-init data is deferred into `unit_post_text` and emitted from `emit_unit_end()`.

## Risks

The file has many explicit unsupported areas: non-32-bit base types, complex initializers, bitfields, global struct/union variables, stack struct/member addressing, labels/goto, non-32-bit arguments, inline asm, and floating point. Several paths assert or abort for unimplemented cases, including complex initializers and impossible operand classes. Stack layout and argument offsets are marked wrong or alignment-insensitive. Register allocation exits on exhaustion, and constant storage has noted leaks. Some output is mixed direct `printf()` pseudo-IR and buffered assembly, which makes behavior fragile.

## Test/Build Signals

Useful signals are successful compilation of this backend with the Sparse library and smoke-running `compile.c`'s driver on small C inputs containing scalar globals, simple functions, conditionals, loops, and calls. Negative tests should cover known unsupported constructs and verify they warn or fail predictably. Because many paths depend on evaluated `ctype`, parser plus evaluator integration tests are more valuable than isolated unit tests.
