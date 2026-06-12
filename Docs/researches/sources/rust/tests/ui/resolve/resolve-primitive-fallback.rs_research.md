# Research: sources/rust/tests/ui/resolve/resolve-primitive-fallback.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve primitive fallback`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 11 physical lines, 10 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `fn main() {`; `std::mem::size_of(u16);`; `let _: ::u8;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-primitive-fallback.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ edition:2015. Expected diagnostics include: `ERROR expected value, found builtin type u16`; `ERROR function takes 0 arguments but 1 argument was supplied`; `ERROR cannot find type u8 in the crate root`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
