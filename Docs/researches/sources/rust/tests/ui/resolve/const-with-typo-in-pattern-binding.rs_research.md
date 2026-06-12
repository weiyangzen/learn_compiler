# Research: sources/rust/tests/ui/resolve/const-with-typo-in-pattern-binding.rs

## Purpose
This negative UI test covers Rust name resolution for `const with typo in pattern binding`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: const/static `X`, fn `main`, const/static `god`, const/static `GOOD`, const/static `BAD`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 45 physical lines, 42 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 21 inline diagnostic marker lines. Representative code fragments: `#![deny(unreachable_patterns)]`; `#![allow(non_snake_case, non_upper_case_globals)]`; `mod x {`; `pub use std::env::consts::ARCH;`; `const X: i32 = 0;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod x {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/const-with-typo-in-pattern-binding.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 9 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![deny(unreachable_patterns)] //~ NOTE the lint level is defined here; #![allow(non_snake_case, non_upper_case_globals)]. Expected diagnostics include: `NOTE the lint level is defined here`; `NOTE there is a constant of the same name`; `NOTE there is a binding of the same name`; `NOTE matches any value`; `ERROR unreachable pattern`; `NOTE no value can reach this`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
