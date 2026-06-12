# Research: sources/rust/tests/ui/resolve/resolve-issue-135614-assoc-const.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve issue 135614 assoc const`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `MyDefault`, const/static `DEFAULT`, fn `foo`, fn `bar`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 30 physical lines, 22 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `#![cfg_attr(import_trait_associated_functions, feature(import_trait_associated_functions))]`; `use MyDefault::DEFAULT;`; `trait MyDefault {`; `const DEFAULT: Self;`; `}`; `impl MyDefault for u32 {`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use MyDefault::DEFAULT`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-issue-135614-assoc-const.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ revisions: normal import_trait_associated_functions; #![cfg_attr(import_trait_associated_functions, feature(import_trait_associated_functions))]. Expected diagnostics include: `ERROR refutable pattern in local binding`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
