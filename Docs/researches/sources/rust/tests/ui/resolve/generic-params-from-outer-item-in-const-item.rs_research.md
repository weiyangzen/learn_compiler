# Research: sources/rust/tests/ui/resolve/generic-params-from-outer-item-in-const-item.rs

## Purpose
This negative UI test covers Rust name resolution for `generic params from outer item in const item`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `outer`, const/static `K`, const/static `C`, const/static `I`, struct `S`, const/static `_`, trait `Tr`, struct `U32`, const/static `N`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 42 physical lines, 34 nonblank lines, 3 attribute/directive-style Rust attribute lines, and 6 inline diagnostic marker lines. Representative code fragments: `#![cfg_attr(generic_const_items, feature(generic_const_items))]`; `#![feature(generic_const_exprs)]`; `#![allow(incomplete_features)]`; `fn outer<T: Tr>() {`; `const K: u32 = T::C;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/generic-params-from-outer-item-in-const-item.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ revisions: default generic_const_items; #![cfg_attr(generic_const_items, feature(generic_const_items))]; #![feature(generic_const_exprs)] // only used for the test case "outer struct"; #![allow(incomplete_features)]. Expected diagnostics include: `ERROR can't use generic parameters from outer item`; `HELP try using a local let binding instead`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
