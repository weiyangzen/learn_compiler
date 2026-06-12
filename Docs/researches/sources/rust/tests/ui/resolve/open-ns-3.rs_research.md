# Research: sources/rust/tests/ui/resolve/open-ns-3.rs

## Purpose
This negative UI test covers Rust name resolution for `open ns 3`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 14 physical lines, 12 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `fn main() {`; `let _ = my_api::utils::root_helper();`; `let _ = my_api::utils::utils_helper();`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/open-ns-3.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-crate: my_api::utils=open-ns-my_api_utils.rs; @ aux-crate: my_api=open-ns-mod-my_api.rs; @ compile-flags: -Z namespaced-crates; @ edition: 2024. Expected diagnostics include: `ERROR cannot find function utils_helper in module my_api::utils [E0425]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
