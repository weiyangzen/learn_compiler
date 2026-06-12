# Research: sources/rust/tests/ui/resolve/slice-as-slice.rs

## Purpose
This negative UI test covers Rust name resolution for `slice as slice`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Meow`, trait `ComponentSlice`, fn `as_slice`, fn `a`, fn `b`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 26 physical lines, 20 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `struct Meow;`; `trait ComponentSlice<T> {`; `fn as_slice(&self) -> &[T];`; `}`; `impl ComponentSlice<u8> for [Meow] {`; `fn as_slice(&self) -> &[u8] {`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/slice-as-slice.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ check-pass. Expected diagnostics include: `WARN a method with this name may be added to the standard library in the future`; `WARN once this associated item is added to the standard library, the ambiguity may cause an error or change in behavior!`. Pass/build markers in the source are the strongest success signal.
