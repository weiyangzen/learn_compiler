# Research: sources/rust/src/tools/clippy/tests/ui/map_all_any_identity.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `map_all_any_identity` lint through focused positive and negative UI cases for map all any identity behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/map_all_any_identity.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 23 lines and 2 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `map_all_any_identity`.
- Crate attributes/directives: `warn(clippy::map_all_any_identity)`.
- Local definitions: fn `main`, macro `map`.
- Notable APIs and syntax under test: `map`.

## Control Flow
- Execution is organized around fn `main`.
- Local types (macro `map`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `2` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `map_all_any_identity`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/map_all_any_identity.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `map_all_any_identity` diagnostics at 2 annotated location(s).
