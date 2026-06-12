# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/lower/format_args.rs

## Purpose

This file lowers `format_args!` syntax into HIR expressions that approximate the compiler expansion for several supported Rust toolchain eras. It parses format templates, captures explicit and implicit arguments, records source mappings for captures, and emits desugared calls to core formatting lang items.

## Important APIs/Data Structures

- `ExprCollector::collect_format_args(f, syntax_ptr) -> ExprId` is the main entry point.
- `FormatArgumentsCollector`, `FormatArgs`, `FormatArgsPiece`, `FormatArgument`, `FormatPlaceholder`, `FormatOptions`, and related enums describe parsed format templates and arguments.
- `ArgumentType` records whether an argument is formatted with a `FormatTrait` or used as a `usize` count.
- `collect_format_args_after_1_93_0_impl` implements the newer bytecode-based `Arguments::new` lowering.
- `collect_format_args_before_1_93_0_impl` dispatches older `new_v1_formatted`-style lowering, including a split for pre/post Rust 1.89 behavior.
- `make_format_spec`, `make_count_before_1_93_0`, `make_count_after_1_93_0`, and `make_argument` synthesize HIR for placeholder specs, width/precision counts, and `core::fmt::Argument` constructors.

## Control Flow

`collect_format_args` first collects macro arguments as `FormatArgument` entries. Named arguments become `FormatArgumentKind::Named`; all argument expressions are lowered immediately. It then tries to expand the template expression to a string. If the template is available, it calls `format_args::parse`, providing callbacks for implicit named captures and capture-span mapping. Implicit captures allocate `Expr::Path` expressions and record `implicit_capture_to_source`; non-root hygiene is recorded on synthetic path expressions.

The final HIR shape depends on available lang items. If `FormatCount` is absent, the file assumes the newest layout and generates bytecode plus `core::fmt::Arguments::new`. Literal-only templates use `Arguments::from_str`, with orphan argument expressions preserved in a surrounding block when needed. Placeholder templates build an argument map of unique `(argument, trait/count)` uses, generate temporary bindings for borrowed arguments and formatted argument arrays, then call `Arguments::new` inside an unsafe block.

When `FormatCount` exists, older lowering constructs literal pieces, placeholder formatting options, and argument arrays for `Arguments::new_v1_formatted`. For toolchains before 1.89, it also generates `UnsafeArg::new`; for 1.89 and later it calls the three-argument `new_v1_formatted` inside an unsafe block. Width and precision counts become either literal/implied/parameter count expressions in the older path, or compact encoded count indexes in the newer bytecode path.

## Dependencies

The file depends on `crate::hir::format_args` parsing and model types, `ExprCollector` allocation and lang-item helpers, `Path`, `Name`, `Symbol`, `SyntaxContext`, syntax AST pointers, and type-ref raw/reference mutability types. It uses `base_db::FxIndexSet` to preserve unique argument ordering and `BuiltinUint` for numeric literal typing.

Lang item dependencies include formatting-related targets such as `FormatArguments`, `FormatArgument`, `FormatCount`, `FormatUnsafeArg`, `FormatPlaceholder`, and `FormatAlignment`.

## Integration Points

`lower.rs` delegates `ast::Expr::FormatArgsExpr` directly to `collect_format_args`. The resulting HIR is used by type inference to validate formatting traits and count arguments. `make_argument` deliberately maps the synthetic formatting constructor path back to the original argument expression so trait errors appear at useful source locations.

Template capture integration is stored in `ExpressionStoreBuilder.template_map.format_args_to_captures` and `implicit_capture_to_source`. This gives IDE features a bridge from format placeholders or implicit captures back to syntax ranges, including macro-expanded templates when direct ranges are available.

The file adapts to workspace/toolchain capabilities through lang-item presence and `workspace_data(...).is_atleast_187()`, so it is part of rust-analyzer's multi-toolchain compatibility layer.

## Risks

This lowering mirrors unstable internal compiler representations, so the main risk is drift from rustc formatting internals. Bytecode constants, flag bit positions, placeholder record layouts, constructor names, and lang-item availability checks must stay aligned with supported toolchains.

Source mapping is also delicate. Direct literals can produce template ranges; macro-expanded strings cannot always do so. Synthetic temporaries must preserve argument evaluation/inference and avoid making unused unsafe diagnostics appear on user code. The code has known FIXME comments for too many arguments, dropped invalid count arguments, and lack of `super let`, each of which can affect diagnostics or type checking in edge cases.

Argument indexing uses `usize::MAX` sentinels for invalid references and later truncates indexes in bytecode paths; malformed or huge format strings need careful diagnostic handling to avoid misleading HIR.

## Test/Build Signals

Important tests should cover literal-only format strings, empty templates, implicit named captures, explicit named and positional arguments, repeated arguments with different traits, width and precision by literal and argument, debug hex/alignment/fill/sign flags, malformed placeholders, orphan arguments, macro-expanded templates, and behavior across supported toolchain lang-item combinations. Build signals should include `hir-def` and downstream `hir-ty` formatting diagnostics because this file intentionally shapes where trait errors are reported.
