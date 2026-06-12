# Research: sources/rust/tests/ui/attributes/export/exportable.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/export/exportable.rs`. It enables `export_stable, inherent_associated_types`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `foo1`, `foo2`, `foo3`, `foo4`, `main`, `S`, `S1`, `S2`, `S3`, `E`, `Trait`; plus 7 more.
Attributes and feature gates: `crate_type`, `allow`, `feature`, `export_stable`, `repr`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`, `loops and control-flow exits`, `compile-time constants or const generics`.
Inline diagnostics/signals: `^ ERROR private items are not exportable`, `^ ERROR only functions with "C" ABI are exportable`, `^ ERROR types with unstable layout are not exportable`, `^ ERROR function with `#[export_stable]` attribute uses type `Box<fn_sig::S>`, which is not exportable`, `^ ERROR method with `#[export_stable]` attribute uses type `&impl_item::S`, which is not exportable`, `^ ERROR method with `#[export_stable]` attribute uses type `impl_item::S`, which is not exportable`, `^ ERROR generic functions are not exportable`, `^ ERROR function with `#[export_stable]` attribute uses type `(u32,)`, which is not exportable`, `^ ERROR function with `#[export_stable]` attribute uses type `[i32; 4]`, which is not exportable`, `^ ERROR function with `#[export_stable]` attribute uses type `extern "C" fn()`, which is not exportable`; plus 4 more.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `compile-flags: -Zunstable-options -Csymbol-mangling-version=v0`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 139 source lines; 0 `async` tokens; 0 `.await` tokens; 30 attribute lines; 16 inline diagnostic markers.
