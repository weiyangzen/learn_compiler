# Research: sources/rust/tests/ui/resolve/derive-macro-2.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `derive macro 2`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `Zeroable`, trait `Pod`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 18 physical lines, 13 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `extern crate issue_112831_aux;`; `use issue_112831_aux::Zeroable;`; `mod z {`; `pub trait Zeroable {}`; `}`; `use z::*;`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate issue_112831_aux`, `use issue_112831_aux::Zeroable`, `mod z {`, `use z::*`, `mod pod {`, `use super::*`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/derive-macro-2.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ check-pass; @ proc-macro: issue-112831-aux.rs. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
