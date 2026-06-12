# Research: sources/rust-clippy/clippy_lints/src/absolute_paths.rs

## Purpose
This file implements the `ABSOLUTE_PATHS` restriction lint, warning on long absolute item paths that should usually be imported with `use`.

## Important APIs/data structures
`AbsolutePaths` stores `absolute_paths_max_segments` and `absolute_paths_allowed_crates` from `Conf`. The lint is declared with `declare_clippy_lint!` and registered by `impl_lint_pass!`. The pass implements `LateLintPass::check_path`.

## Control flow
`check_path` filters trivial paths, discounts enum/trait suffix segments, detects root/crate/extern-crate starts, checks configured maximum length and allowlist, skips use items, macro expansion, and proc-macro-originated paths, then emits `span_lint`.

## Dependencies
It depends on HIR path resolution, `DefKind`, crate root `DefId`, Clippy config, `FxHashSet`, and `clippy_utils::is_from_proc_macro`.

## Integration points
The lint is configured from `clippy.toml` through `Conf` and runs as a late lint pass over resolved HIR paths.

## Risks
Path classification relies on HIR resolution and intentionally misses macro paths, derive macros, and attribute macros as documented.

## Test/build signals
UI tests should cover allowed crates, maximum segment settings, use items, and macro/proc-macro exclusions. Build validates the late-pass registration.
