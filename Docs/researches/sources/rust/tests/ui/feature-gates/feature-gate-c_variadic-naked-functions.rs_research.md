# Research: sources/rust/tests/ui/feature-gates/feature-gate-c_variadic-naked-functions.rs

## Purpose
This UI test verifies that the `no_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: VaList; functions: c_variadic_sysv64, c_variadic_c; attributes: feature(no_core, lang_items, rustc_attrs), feature(c_variadic, abi_x86_interrupt, naked_functions_rustic_abi), no_core, repr(C)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates minicore; imports minicore::*; core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-c_variadic-naked-functions.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-c_variadic-naked-functions.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
compile flags: --target x86_64-unknown-linux-gnu; target/test filters: //@ needs-llvm-components: x86, //@ ignore-backends: gcc; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ add-minicore; //@ compile-flags: --target x86_64-unknown-linux-gnu; //@ needs-llvm-components: x86; //@ ignore-backends: gcc

Feature attributes under test or enabled for setup: no_core, lang_items, rustc_attrs, c_variadic, abi_x86_interrupt, naked_functions_rustic_abi

Representative diagnostic markers: //~^ ERROR Naked c-variadic `extern "sysv64"` functions are unstable
