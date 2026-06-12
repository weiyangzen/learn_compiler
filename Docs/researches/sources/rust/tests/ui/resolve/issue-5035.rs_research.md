# Research: sources/rust/tests/ui/resolve/issue-5035.rs

## Purpose
This negative UI test covers Rust name resolution for `issue 5035`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `I`, type `K`, fn `main`. Main semantic features: trait object or dyn coercion, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 11 physical lines, 8 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `trait I {}`; `type K = dyn I;`; `impl K for isize {}`; `use crate::ImportError;`; `impl ImportError for () {}`; `fn main() {}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use crate::ImportError`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/issue-5035.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ dont-require-annotations: NOTE. Expected diagnostics include: `ERROR expected trait, found type alias K`; `ERROR unresolved import crate::ImportError [E0432]`; `NOTE no ImportError in the root`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
