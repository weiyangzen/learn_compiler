# Research: sources/rust/tests/ui/resolve/issue-3907.rs

## Purpose
This negative UI test covers Rust name resolution for `issue 3907`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: type `Foo`, struct `S`, fn `bar`, fn `main`. Main semantic features: trait object or dyn coercion, associated types/projections, name resolution and imports. The source is small and purpose-built: 20 physical lines, 15 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `extern crate issue_3907;`; `type Foo = dyn issue_3907::Foo;`; `struct S {`; `name: isize`; `}`; `impl Foo for S {`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:issue-3907.rs`, `extern crate issue_3907`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/issue-3907.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-build:issue-3907.rs. Expected diagnostics include: `ERROR expected trait, found type alias Foo`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
