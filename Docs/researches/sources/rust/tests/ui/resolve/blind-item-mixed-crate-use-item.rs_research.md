# Research: sources/rust/tests/ui/resolve/blind-item-mixed-crate-use-item.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `blind item mixed crate use item`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `f`, fn `g`, const/static `BAR`, struct `Data`, fn `main`, const/static `BAR2`, struct `Data2`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 25 physical lines, 19 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `mod m {`; `pub fn f<T>(_: T, _: (), _: ()) { }`; `pub fn g<T>(_: T, _: (), _: ()) { }`; `}`; `const BAR: () = ();`; `struct Data;`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:blind-item-mixed-crate-use-item-foo.rs`, `@ aux-build:blind-item-mixed-crate-use-item-foo2.rs`, `mod m {`, `use m::f`, `extern crate blind_item_mixed_crate_use_item_foo as foo`, `use m::g`, `extern crate blind_item_mixed_crate_use_item_foo2 as foo2`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/blind-item-mixed-crate-use-item.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass; @ aux-build:blind-item-mixed-crate-use-item-foo.rs; @ aux-build:blind-item-mixed-crate-use-item-foo2.rs. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
