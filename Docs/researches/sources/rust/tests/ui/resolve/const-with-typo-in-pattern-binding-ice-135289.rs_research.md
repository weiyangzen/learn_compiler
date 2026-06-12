# Research: sources/rust/tests/ui/resolve/const-with-typo-in-pattern-binding-ice-135289.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `const with typo in pattern binding ice 135289`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: const/static `_A`, fn `f`, fn `main`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 17 physical lines, 14 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![warn(unreachable_patterns)]`; `extern crate fake_matches;`; `const _A: u64 = 0;`; `pub fn f() -> u64 {`; `0`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build: fake_matches.rs`, `extern crate fake_matches`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/const-with-typo-in-pattern-binding-ice-135289.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: #![warn(unreachable_patterns)] // needed to reproduce the ICE described in #135289; @ check-pass; @ aux-build: fake_matches.rs. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
