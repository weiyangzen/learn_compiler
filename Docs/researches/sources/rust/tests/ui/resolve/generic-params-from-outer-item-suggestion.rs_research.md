# Research: sources/rust/tests/ui/resolve/generic-params-from-outer-item-suggestion.rs

## Purpose
This negative UI test covers Rust name resolution for `generic params from outer item suggestion`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `size_plus_one`, const/static `fn`, const/static `size`, struct `A`, const/static `VALUE`, fn `f`, const/static `K`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 39 physical lines, 32 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 15 inline diagnostic marker lines. Representative code fragments: `#![allow(unused, non_snake_case)]`; `const fn size_plus_one<T:Sized>() -> usize {`; `const size: usize = core::mem::size_of::<T>();`; `size + 1`; `}`; `struct A;`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/generic-params-from-outer-item-suggestion.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 12 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-rustfix; #![allow(unused, non_snake_case)]. Expected diagnostics include: `NOTE type parameter from outer item`; `ERROR can't use generic parameters from outer item`; `NOTE nested items are independent`; `NOTE a const is a separate item`; `NOTE use of generic parameter from outer item`; `NOTE generic parameter used in this inner constant item`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
