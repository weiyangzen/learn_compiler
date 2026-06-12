# Research: sources/rust/tests/ui/resolve/conflicting-primitive-names.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `conflicting primitive names`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: macro `make_ty_mod`, fn `assignment`, fn `access`, fn `main`. Main semantic features: array repeat expressions, name resolution and imports. The source is small and purpose-built: 30 physical lines, 24 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![allow(non_camel_case_types)]`; `#![allow(unused)]`; `macro_rules! make_ty_mod {`; `($modname:ident, $ty:tt) => {`; `mod $modname {`; `struct $ty {`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod $modname {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/conflicting-primitive-names.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ check-pass; #![allow(non_camel_case_types)]; #![allow(unused)]. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
