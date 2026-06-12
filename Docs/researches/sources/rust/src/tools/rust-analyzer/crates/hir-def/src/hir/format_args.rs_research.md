# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/hir/format_args.rs

## Purpose

`format_args.rs` parses format string templates and argument metadata into HIR-side structures used by `format_args!` lowering. It records literal/template pieces, placeholder positions, formatting traits/options, explicit/captured arguments, unused explicit arguments, and name usage callbacks.

## Important APIs and Data Structures

- Main output: `FormatArgs { template, arguments, orphans }`.
- Template structures: `FormatArgsPiece`, `FormatPlaceholder`, `FormatArgPosition`, and `FormatArgPositionKind`.
- Formatting descriptors: `FormatTrait`, `FormatOptions`, `FormatSign`, `FormatDebugHex`, `FormatAlignment`, and `FormatCount`.
- Argument structures: `FormatArguments`, `FormatArgument`, `FormatArgumentKind`, and `FormatArgumentsCollector`.
- Main parser function: `parse(...) -> FormatArgs`.

## Control Flow

`parse` extracts the string value and raw-string style, runs `rustc_parse_format::Parser`, and returns an empty template on string or parse errors. It translates parser pieces into interned literal pieces and placeholders. A local `lookup_arg` closure resolves numeric, implicit, and named references against explicit arguments; missing direct-literal named references synthesize captured arguments, while macro-expanded strings record invalid references instead. Width and precision counts can themselves reference arguments. The collector tracks explicit vs captured arguments and splits unnamed/named argument sections.

Unused explicit arguments become `orphans` so lowering can retain their expressions even if the format template does not reference them. Usage callbacks record named/captured references and their spans.

## Dependencies

The file depends on `rustc_parse_format`, `syntax` string/AST pointer APIs, `span::SyntaxContext`, `hir_expand::Name`, interned `Symbol`, `either::Either`, `stdx::TupleExt`, and expression IDs from HIR.

## Integration Points

Lowering of builtin `format_args!` calls passes the format literal, collected argument expressions, synthesis callback for captured names, and usage callback into `parse`. Body tests in `expr_store/tests/body.rs` compare desugared format-args HIR across version-specific behavior.

## Risks

Implicit capture is disabled for non-direct literals, matching Rust's macro-expanded format-string restrictions. Named arguments can be referenced numerically, invalid references are currently only collected with FIXME diagnostics, and captured argument syntax points at the whole string expression. Collector ordering is strict: captured arguments must be appended after explicit ones.

## Test/Build Signals

Signals include body expect tests for builtin format-args desugaring before and after version changes, plus build-time compatibility with `rustc_parse_format` parser data structures. Useful behavioral signals are correct argument indexes, orphan retention, named/captured usage recording, and width/precision argument handling.
