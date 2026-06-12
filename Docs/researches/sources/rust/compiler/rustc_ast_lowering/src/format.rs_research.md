# Research: sources/rust/compiler/rustc_ast_lowering/src/format.rs

## Purpose

This file lowers AST `FormatArgs` into HIR expressions constructing `core::fmt::Arguments`. It also performs optional optimizations for nested format argument flattening and literal inlining. The lowering encodes the format template into the compact bytecode expected by `core::fmt`, builds the required `fmt::Argument` array, and preserves evaluation order by storing arguments in a temporary tuple.

## Important APIs/data structures

- `LoweringContext::lower_format_args` is the entry point called by expression lowering for `ExprKind::FormatArgs`.
- `try_inline_lit`, `int_ty_max`, and `uint_ty_max` determine whether a literal argument can be inlined into the format string.
- `inline_literals` replaces simple `{}` display placeholders with literal text and removes now-unused arguments.
- `flatten_format_args` merges nested `format_args!` expressions into the outer template when safe.
- `ArgumentType` distinguishes formatting trait constructors from `usize` arguments used for width/precision.
- `make_argument` builds `<core::fmt::Argument>::new_*` calls for each unique argument/format-trait pair.
- `make_count` records width/precision argument dependencies in the argument map.
- `expand_format_args` performs the actual HIR construction.
- `for_all_argument_indexes` walks template placeholders, width args, and precision args to rewrite indexes after inlining or flattening.

## Control flow

`lower_format_args` computes whether the const `from_str` constructor may be used based on whether the original arguments are empty. It marks the macro span as `DesugaringKind::FormatLiteral`, optionally flattens nested format args and inlines literals when the unstable option is enabled, and then calls `expand_format_args`.

`flatten_format_args` scans the template for Display or Debug placeholders whose argument is exclusively a nested `FormatArgs` expression. It removes the nested argument from the outer argument list, inserts the nested arguments in-place to preserve evaluation order, rewrites indexes for shifted arguments, and splices the nested template pieces into the outer template.

`inline_literals` scans placeholders for default Display formatting of literal string or in-range integer arguments. Matching placeholders become literal template pieces. Afterward, unused inlined arguments are removed and all remaining template indexes are rewritten.

`expand_format_args` builds a unique `FxIndexMap` from `(argument_index, ArgumentType)` to placeholder span. It encodes literals and placeholders into bytecode, including flags, width, precision, alignment, sign, alternate/debug/zero-pad options, and optional explicit argument positions. A template that is only a literal lowers directly to `FormatArguments::from_str` or `from_str_nonconst`.

When runtime arguments exist, `expand_format_args` emits a first `super let args = (&arg0, &arg1, ...)` tuple to enforce evaluation order. It then emits a second `super let args = [Argument::new_*(args.N), ...]` array over the unique argument map. Finally it builds an unsafe compiler-generated call to `FormatArguments::new(byte_template, &args)`, wrapped in a block if let-statements were needed.

## Dependencies

The file depends on AST format structures from `rustc_ast`, HIR expression types from `rustc_hir`, `FxIndexMap`, `FmtDebug` session options, span/symbol utilities from `rustc_span`, and many HIR helper methods on `LoweringContext` defined in `expr.rs` and sibling lowering modules.

## Integration points

Expression lowering delegates `ExprKind::FormatArgs` here. The generated HIR relies on lang items `FormatArguments` and `FormatArgument`, symbols for constructor names such as `new_display`, `new_debug`, `from_usize`, `from_str`, and `new`, and core format bytecode compatibility with `library/core/src/fmt/mod.rs`.

The code is sensitive to compiler options: `flatten_format_args` controls optimization, and `fmt_debug` selects between debug constructors and `new_debug_noop`.

## Risks

- The bytecode encoding must match `core::fmt`; flag or field layout drift breaks formatted output.
- Argument index rewriting after flattening/inlining must include normal placeholders plus width and precision references.
- Evaluation order is preserved by the initial tuple binding; removing or reordering it can change program semantics.
- `allow_const` is based on pre-optimization argument presence so optimized-away arguments do not incorrectly allow const construction.
- Large argument maps are truncated to `u16` in bytecode; the file emits an error when the unique map exceeds the limit.
- Literal inlining must respect literal type bounds, including target-dependent `isize`/`usize` sizes.

## Test/build signals

Tests should cover simple literal-only format args, multiple format traits for the same argument, width/precision arguments, captured arguments, flattening nested `format_args!`, literal inlining, debug constructor selection, large literal chunking, argument evaluation order, and too-many-arguments diagnostics. Build signals include successful AST lowering and compatibility with core formatting tests.
