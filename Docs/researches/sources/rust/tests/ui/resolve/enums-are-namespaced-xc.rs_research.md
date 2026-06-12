# Research: sources/rust/tests/ui/resolve/enums-are-namespaced-xc.rs

## Purpose
This negative UI test covers Rust name resolution for `enums are namespaced xc`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 11 physical lines, 10 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `extern crate namespaced_enums;`; `fn main() {`; `let _ = namespaced_enums::A;`; `let _ = namespaced_enums::B(10);`; `let _ = namespaced_enums::C { a: 10 };`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:namespaced_enums.rs`, `extern crate namespaced_enums`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/enums-are-namespaced-xc.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-build:namespaced_enums.rs. Expected diagnostics include: `ERROR cannot find value A`; `ERROR cannot find function, tuple struct or tuple variant B`; `ERROR cannot find struct, variant or union type C`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
