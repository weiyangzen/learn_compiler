# Research: sources/rust/tests/ui/resolve/auxiliary/fake_matches.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `fake matches`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: macro `assert_matches`. Main semantic features: array repeat expressions. The source is small and purpose-built: 13 physical lines, 11 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#[macro_export]`; `macro_rules! assert_matches {`; `( $e:expr , $($pat:pat)|+ ) => {`; `match $e {`; `$($pat)|+ => (),`; `_ => (),`.

## Control Flow
A `match` expression drives branch-sensitive checking. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve/auxiliary` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/auxiliary/fake_matches.rs`. Because it is under an `auxiliary` directory, it is likely compiled as support code for another listed UI test rather than as the main diagnostic fixture.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ edition: 2018. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. The build signal is successful compilation when used directly or as an auxiliary crate by another UI test.
