# Research: sources/rust-clippy/clippy_lints/src/std_instead_of_core.rs

## Purpose
Implements `ALLOC_INSTEAD_OF_CORE`, `STD_INSTEAD_OF_ALLOC`, and `STD_INSTEAD_OF_CORE`. These restriction lints encourage importing items from the minimal crate (`core` or `alloc`) when the resolved item is reexported through a broader crate.

## Important APIs/Data Structures
`StdReexports` stores pending `lint_points: Option<(Span, Vec<LintPoint>)>` and the configured `Msrv`. `LintPoint` is either `Available(span, lint, used_mod, replace_with)` or `Conflict`. `get_first_segment` handles normal and global paths. `is_stable` walks parent definitions to ensure the target was stable for the configured MSRV.

## Control Flow
`check_path` inspects resolved paths whose first segment is a crate root. If the path starts with `std` but resolves to `core` or `alloc`, or starts with `alloc` but resolves to `core`, it buffers a lint point. `lint_if_finish` groups adjacent path segments from the same crate-name span. Post hooks for block, body, and crate flush buffered points through `emit_lints`, which emits a machine-applicable crate-segment replacement only when all grouped points agree and otherwise emits help at individual item spans.

## Dependencies
The lint depends on HIR paths, `Res`, `DefKind`, crate names from `tcx`, stability metadata, MSRV config, macro/proc-macro filtering, and Clippy diagnostics.

## Integration Points
It is configuration-sensitive through `Conf::msrv`. It also integrates with rustc stability metadata so it avoids recommending imports from `core`/`alloc` before a move was stable for the crate's declared MSRV.

## Risks
The file comments note partial MSRV awareness for individually moved items. Grouping can produce conflicts when paths sharing a crate segment resolve to different replacement crates, in which case suggestions are downgraded to help.

## Test/Build Signals
No inline tests are present. UI tests should cover `std` to `core`, `std` to `alloc`, `alloc` to `core`, global paths, mixed/conflicting grouped paths, macro/proc-macro exclusions, and MSRV-gated stability.
