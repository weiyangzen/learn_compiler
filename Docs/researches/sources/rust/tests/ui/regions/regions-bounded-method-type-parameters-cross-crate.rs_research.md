# Research: sources/rust/tests/ui/regions/regions-bounded-method-type-parameters-cross-crate.rs

## Purpose
This negative UI test exercises Rust compiler regions/lifetime checking behavior for `regions bounded method type parameters cross crate`. It focuses on how explicit lifetimes, inferred regions, outlives bounds, trait objects, closures, and borrow scopes are accepted or rejected by type checking.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `call_into_maybe_owned`, fn `call_bigger_region`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 24 physical lines, 18 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `extern crate rbmtp_cross_crate_lib as lib;`; `use lib::Inv;`; `use lib::MaybeOwned;`; `use lib::IntoMaybeOwned;`; `fn call_into_maybe_owned<'x,F:IntoMaybeOwned<'x>>(f: F) {`; `f.into_maybe_owned();`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:rbmtp_cross_crate_lib.rs`, `extern crate rbmtp_cross_crate_lib as lib`, `use lib::Inv`, `use lib::MaybeOwned`, `use lib::IntoMaybeOwned`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/regions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/regions/regions-bounded-method-type-parameters-cross-crate.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk is concentrated in subtle lifetime generalization, variance, and outlives inference changes; a compiler refactor could accept an escaping borrow, reject a valid coercion, or shift diagnostics away from the annotated span. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ aux-build:rbmtp_cross_crate_lib.rs. Expected diagnostics include: `ERROR lifetime may not live long enough`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
