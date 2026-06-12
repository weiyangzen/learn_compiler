# Research: sources/rust/tests/ui/resolve/reference-clone-nonclone-11820.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `reference clone nonclone 11820`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `NoClone`, fn `main`. Main semantic features: associated types/projections, array repeat expressions. The source is small and purpose-built: 15 physical lines, 10 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![allow(noop_method_call)]`; `struct NoClone;`; `fn main() {`; `let rnc = &NoClone;`; `let rsnc = &Some(NoClone);`; `let _: &NoClone = rnc.clone();`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/reference-clone-nonclone-11820.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass; #![allow(noop_method_call)]. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
