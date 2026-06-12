# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/display.rs

## Purpose
`display.rs` implements the `HirDisplay` formatting framework for turning `hir-ty` types, constants, bounds, signatures, paths, and type references into diagnostic text, test text, or source-code-oriented text. It is a central presentation layer between typed internal representations and user-facing strings.

## Important APIs/Data Structures
- `HirWrite` extends `fmt::Write` with optional location-link hooks for definitions and generic parameters.
- `HirFormatter` carries the database, interner, output sink, truncation state, entity limits, display kind, display target, closure style, lifetime display policy, and recursion guard for bounds.
- `HirDisplay` is the main trait with helpers such as `display`, `display_truncated`, `display_limited`, `display_source_code`, `display_test`, and `display_with_container_bounds`.
- `DisplayTarget` stores the target crate and edition.
- `DisplayKind` separates diagnostics, source-code generation, and tests.
- `HirDisplayError` and `DisplaySourceCodeError` represent formatting failures, including source-code path lookup, coroutine, opaque type, and cycle errors.
- `ClosureStyle`, `DisplayLifetime`, and `SizedByDefault` control specialized rendering choices.
- `HirDisplayWithExpressionStore` and `hir_display_with_store` adapt expression-store-backed syntax references to the same formatting framework.

## Control Flow
Display starts by wrapping a value in `HirDisplayWrapper`, which builds a `HirFormatter` and calls `hir_fmt`. The formatter buffers writes enough to track output size and truncation while forwarding to the final sink. Source-code display uses `DisplayKind::SourceCode` and can fail when a valid source path or source syntax cannot be produced.

Type formatting switches on `TyKind`, rendering primitives, pointers, references, tuples, arrays, functions, ADTs, aliases, opaques, closures, coroutine closures, params, dynamic trait objects, errors, inference variables, coroutines, and internal placeholder types. Constants are rendered from evaluated allocations or valtrees, using layout and memory maps for compound values. Bound formatting groups clauses into Rust-like `impl Trait`, `dyn Trait`, `Fn(...) -> ...`, associated type bindings, lifetime bounds, and `Sized` or `?Sized` defaults.

Expression-store display reconstructs source-like type refs, lifetime refs, type bounds, paths, and generic arguments from `ExpressionStore` IDs. Path display handles plain, crate, self, super, `$crate`, type anchors, parenthesized function-trait sugar, return-type notation, and associated type bindings.

## Dependencies
- `hir_def` supplies signatures, generic params, paths, type refs, visibility, item scope, lang items, and expression stores.
- `next_solver` supplies the core type, const, trait, clause, term, region, generic-arg, and inference-context representations.
- `layout`, `consteval`, `MemoryMap`, and MIR padding utilities support evaluated constant rendering.
- `find_path` is used for source-code-safe ADT paths.
- `utils::fn_traits` and `detect_variant_from_bytes` support trait-bound and enum-constant formatting.

## Integration Points
- Diagnostics use `HirDisplay` for user-facing type and pattern strings.
- Match diagnostics use the same display framework to format uncovered patterns.
- MIR pretty-printing and const-eval shims can format types, constants, and closures through the wrapper APIs.
- Source-code generation paths use `display_source_code` to produce insertable Rust syntax, with explicit errors when that is not possible.
- `HirWrite` link hooks allow consumers to attach location metadata without changing formatting logic.

## Risks
- Formatting is context-sensitive; using diagnostics display where source-code display is required can produce unqualified or non-compilable text.
- Source-code display can fail for missing paths, opaque types when disallowed, coroutines, or recursive bounds.
- Constant rendering depends on correct layouts, target data, memory maps, and variant detection from bytes.
- Bound formatting has recursion guards, but new alias forms or predicate shapes can still produce cycles or odd output.
- Lifetime display options are approximate and may render lifetimes differently from exact source syntax.
- Large or recursive types rely on truncation and entity limits to remain usable in UI contexts.

## Test/Build Signals
- Existing display tests should exercise `display_source_code`, diagnostics display, and test display modes.
- Important cases include ADT path qualification, generic defaults elision, opaque and projection types, dyn/impl trait bounds, closures, coroutine displays, const scalar rendering, arrays/slices/tuples, visibility formatting, and expression-store path formatting.
- Build failures in this file often indicate type-system representation changes that require display updates across many `TyKind`, `ConstKind`, `ClauseKind`, or `TypeRef` arms.
