# Research: sources/rust-clippy/clippy_lints/src/format_args.rs

## Purpose

`format_args.rs` implements a late Clippy lint pass for format-like macros. It detects nested `format!`, pointer formatting, redundant `to_string`, uninlined captured arguments, unnecessary `Debug` formatting of path-like types, trailing commas, useless format specs, and redundant borrows in formatting arguments.

## Important APIs/Data Structures

The exported pass is `FormatArgs<'tcx>`, built with `FormatArgs::new(tcx, conf, FormatArgsStorage)`. Important state includes `Msrv`, `ignore_mixed`, `ty_msrv_map`, and caches for derived `Debug` and pointer-format analysis. `FormatArgsExpr` is the per-expression worker over `rustc_ast::FormatArgs`, `FormatArgsPiece`, `FormatPlaceholder`, `FormatParamUsage`, `FormatOptions`, and HIR argument expressions recovered with `find_format_arg_expr`.

## Control Flow

`LateLintPass::check_expr` locates the root macro call, verifies it is a format macro, retrieves parsed format arguments, and runs trailing-comma and placeholder-template checks. The template loop maps placeholders to HIR expressions, checks no-op formatting options, width and precision arguments, redundant borrows, nested format/to_string patterns, `Debug` display alternatives, and pointer formatting. If the MSRV supports format-args capture, it then scans placeholder positions to build multipart suggestions that inline simple identifiers and remove now-unused macro arguments.

## Dependencies

The file depends heavily on `clippy_utils::macros` for macro recognition and parsed format-argument storage, `clippy_utils::diagnostics` for lint emission, MSRV utilities, snippet helpers, type/trait utilities, rustc AST format structures, HIR expressions, trait selection, and `FxHashMap` caches. It also uses `arrayvec` for small placeholder-position collections and `itertools` for alias checks.

## Integration Points

This pass is registered by Clippy as the implementation for eight format-argument lints. It shares `FormatArgsStorage` with other format-related passes such as `format_impl.rs` and `format_push_string.rs`, and its behavior is shaped by configuration keys such as `msrv` and `allow_mixed_uninlined_format_args`.

## Risks

Risk concentrates in suggestion correctness across macro hygiene, editions, numbered format arguments, aliased placeholders, proc macros, and multiline spans. Pointer detection intentionally only follows derived `Debug` implementations and is recursive with a recursion-limit guard. Type-based suggestions depend on rustc trait selection, diagnostic items, and MSRV data, so regressions can be subtle when rustc changes format lowering or trait obligations.

## Test/Build Signals

Build signals are successful Clippy compilation against rustc format AST and trait-selection APIs. Test signals should include UI tests for each lint, macro-expanded inputs, edition-2021 capture gating, numbered and named arguments, width/precision arguments, `format_args!` no-op specs, OsStr/Path display MSRV behavior, derived Debug pointer fields, proc-macro exclusions, and machine-applicable suggestion output.
