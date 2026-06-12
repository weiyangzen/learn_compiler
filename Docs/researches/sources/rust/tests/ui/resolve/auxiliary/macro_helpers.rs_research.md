# Research: sources/rust/tests/ui/resolve/auxiliary/macro_helpers.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `macro helpers`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `helper`, const/static `ERROR`, fn `test`, fn `test_macro`, fn `global_allocator`, fn `global_allocator_macro`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 16 physical lines, 14 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `/* macro namespace. */`; `extern crate proc_macro;`; `use proc_macro::*;`; `use std::str::FromStr;`; `const ERROR: &str = "fn helper() { \"helper\" }";`; `#[proc_macro_attribute] pub fn test`.

## Control Flow
The test is mostly declaration-oriented; compiler behavior is triggered by parsing, type checking, resolving, or validating item definitions rather than by runtime execution. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate proc_macro`, `use proc_macro::*`, `use std::str::FromStr`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve/auxiliary` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/auxiliary/macro_helpers.rs`. Because it is under an `auxiliary` directory, it is likely compiled as support code for another listed UI test rather than as the main diagnostic fixture.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. The build signal is successful compilation when used directly or as an auxiliary crate by another UI test.
