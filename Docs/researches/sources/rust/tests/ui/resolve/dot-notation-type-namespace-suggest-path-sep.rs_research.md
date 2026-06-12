# Research: sources/rust/tests/ui/resolve/dot-notation-type-namespace-suggest-path-sep.rs

## Purpose
This negative UI test covers Rust name resolution for `dot notation type namespace suggest path sep`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: type `Alias`, fn `bar`, fn `main`, macro `Type`, macro `create`, type `method`, type `field`, macro `check_ty`, macro `check_ident`, macro `check_ty_ident`, fn `interaction_with_macros`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 123 physical lines, 104 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 34 inline diagnostic marker lines. Representative code fragments: `type Alias = Vec<u32>;`; `mod foo {`; `fn bar() {}`; `}`; `fn main() {`; `let _ = String.new();`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod foo {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/dot-notation-type-namespace-suggest-path-sep.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 6 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR expected value, found struct String`; `HELP use the path separator`; `ERROR expected value, found struct Vec`; `ERROR expected value, found type alias Alias`; `ERROR expected value, found module foo`; `ERROR expected value, found struct ::std::cell::Cell`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
