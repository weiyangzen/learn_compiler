# Research: sources/rust/src/tools/clippy/clippy_lints/src/absolute_paths.rs

## Purpose
This file implements the `ABSOLUTE_PATHS` restriction lint, which warns when item paths are written with more absolute path segments than configured.

## Important APIs/Data Structures
`AbsolutePaths` stores `absolute_paths_max_segments` and an `FxHashSet<Symbol>` of allowed crate names from `Conf`. `AbsolutePaths::new` converts configuration strings into interned symbols. The lint declaration registers `ABSOLUTE_PATHS`.

## Control Flow
The `LateLintPass::check_path` callback filters out short paths, use items, macro/proc-macro expansions, allowed crates, and enum/trait path segments that should not count. It determines whether the path starts from an external crate, `crate`, or root, then emits `span_lint` when the effective segment count exceeds configuration.

## Dependencies
It depends on `clippy_config`, `clippy_utils::diagnostics`, `clippy_utils::is_from_proc_macro`, rustc HIR path/definition APIs, `FxHashSet`, and `rustc_span` symbols.

## Integration Points
The lint is registered through `impl_lint_pass!` and participates in late HIR linting. Its behavior is driven by Clippy configuration keys for maximum segments and allowed crates.

## Risks
Known limitations include macro calls and derive/attribute macro paths. The path classification is sensitive to rustc HIR `Res` shapes and may miss new kinds of path-like syntax. Aggressive configuration can produce noisy restriction-lint output.

## Test/Build Signals
Expected tests should cover local crate paths, external crate paths, enum/trait item paths, imports, allowed crates, macro expansions, and configured segment thresholds. Successful `clippy_lints` compilation verifies rustc API compatibility.
