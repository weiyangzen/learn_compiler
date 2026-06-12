# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/mismatched_arg_count.rs

## Purpose
This file reports wrong argument counts for function/method calls and wrong field counts in tuple-struct patterns.

## Important APIs/Data Structures
`mismatched_arg_count` consumes `hir::MismatchedArgCount`; `mismatched_tuple_struct_pat_arg_count` consumes `hir::MismatchedTupleStructPatArgCount`. `invalid_args_range` computes focused ranges inside call argument lists or tuple-struct patterns.

## Control Flow
Each public handler formats the expected/found message and calls `invalid_args_range`. The range helper maps call expressions, method calls, and tuple struct patterns, then highlights the whole list for zero expected/found cases, the right parenthesis for missing trailing args, or extra arguments through the closing parenthesis for too many args.

## Dependencies
It depends on `either::Either`, `hir::InFile`, `ide_db::FileRange`, syntax AST argument-list APIs, `AstPtr`, and `adjusted_display_range`.

## Integration Points
HIR computes expected and found counts for calls and tuple pattern constructors; this file turns that into precise editor ranges.

## Risks
Range calculation has to handle calls, methods, patterns, empty arg lists, and macro-expanded syntax. It returns the adjusted fallback range when specific extraction fails. The call-count diagnostic uses `E0107`, which overlaps with generic-argument count diagnostics.

## Test/Build Signals
Tests cover zero/one-argument functions, method-as-function calls, receiver method calls, unknown receivers, tuple structs, enum variants, macro-generated types, rest patterns in macro expansion, C varargs, closures, and related malformed patterns.
