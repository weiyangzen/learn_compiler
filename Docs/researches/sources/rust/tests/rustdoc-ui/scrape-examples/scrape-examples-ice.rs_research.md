# Research: sources/rust/tests/rustdoc-ui/scrape-examples/scrape-examples-ice.rs

## Purpose
This source is a rustdoc scrape-examples option handling test focused on scrape examples ice. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustdoc`, `no_std`, `scrape-examples`.

## Important APIs and Data Structures
The file declares few or no reusable Rust items; its important surface is the crate-level directives, doc comments, and expected diagnostics.
Attributes shape the test surface: `#![no_std`.
Representative first code token: `use core as _;`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `compile-flags: -Z unstable-options --scrape-examples-output-path {{build-base}}/t.calls --scrape-examples-target-crate foobar`. Rust dependencies/imports visible in the source include `use core as _;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc scrape-examples argument validation and example indexing.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Z unstable-options --scrape-examples-output-path {{build-base}}/t.calls --scrape-examples-target-crate foobar`, `check-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![no_std`. The file has 4 lines, giving a compact UI-test surface for golden-output review.
