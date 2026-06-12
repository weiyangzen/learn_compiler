# Research: sources/rust/tests/ui/resolve/proc_macro_generated_packed.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `proc macro generated packed`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Dealigned`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 21 physical lines, 18 nonblank lines, 3 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `extern crate proc_macro_generate_packed;`; `use proc_macro_generate_packed::proc_macro_attribute_that_generates_repr_packed;`; `#[derive(PartialEq)]`; `#[repr(C)]`; `#[proc_macro_attribute_that_generates_repr_packed]`; `struct Dealigned<T>(u8, T);`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate proc_macro_generate_packed`, `use proc_macro_generate_packed::proc_macro_attribute_that_generates_repr_packed`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/proc_macro_generated_packed.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ ignore-parallel-frontend failed to collect active jobs; @proc-macro: proc_macro_generate_packed.rs; @known-bug: #120873; @ failure-status: 101; @ normalize-stderr: "note: .*\n\n" -> ""; @ normalize-stderr: "thread 'rustc'.*panicked.*\n" -> ""; @ normalize-stderr: "(error: internal compiler error: [^:]+):\d+:\d+: " -> "$1:LL:CC: "; @ normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> "". No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. The build signal is successful compilation when used directly or as an auxiliary crate by another UI test.
