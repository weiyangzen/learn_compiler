# Research: sources/rust/tests/ui/resolve/typo-suggestion-named-underscore.rs

## Purpose
This negative UI test covers Rust name resolution for `typo suggestion named underscore`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: const/static `_`, fn `main`, trait `Unknown`, fn `foo`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 14 physical lines, 10 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `const _: () = ();`; `fn main() {`; `a`; `}`; `trait Unknown {}`; `#[allow(unused_imports)]`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use Unknown as _`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/typo-suggestion-named-underscore.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #[allow(unused_imports)]. Expected diagnostics include: `ERROR: cannot find value a in this scope`; `ERROR: cannot find trait A in this scope`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
