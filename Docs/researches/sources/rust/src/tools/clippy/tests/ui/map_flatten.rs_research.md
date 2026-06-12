# Research: sources/rust/src/tools/clippy/tests/ui/map_flatten.rs
## Purpose
This Rust source is a Clippy UI test that checks iterator/option/result `map(...).flatten()` chains that should use `flat_map` or `and_then`. It is scoped to `sources/rust/src/tools/clippy/tests/ui/map_flatten.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 75 lines and 5 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `map_flatten`, `unnecessary_filter_map`, `manual_filter`.
- Crate attributes/directives: `warn(clippy::map_flatten); allow(clippy::unnecessary_filter_map, clippy::manual_filter)`.
- Local definitions: fn `long_span`, fn `do_something`, fn `no_suggestion_if_comments_present`, fn `main`.
- Notable APIs and syntax under test: `map`, `flatten`, `filter_map`, `collect`, `Result`, `Option`.

## Control Flow
- Execution is organized around fn `long_span`, fn `do_something`, fn `no_suggestion_if_comments_present`, fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `5` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `map_flatten`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/map_flatten.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `map_flatten` diagnostics at 5 annotated location(s).
