# Research: sources/rust/tests/rustdoc-ui/intra-doc/extern-crate-load.rs

## Purpose
This source is a intra-doc link resolution test focused on extern crate load. The file contains 4 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `trait Trait`, `type Item`, `struct S`, `fn printf`, `enum E`.
Attributes shape the test surface: `#![deny(rustdoc::broken_intra_doc_links)`.
Documented links or markdown references include `[dep1]`, `[dep2]`, `[dep3]`, `[dep4]`.
Representative first code token: `pub trait Trait {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`trait Trait`, `type Item`, `struct S`, `fn printf`, `enum E`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Harness directives request auxiliary or external crates: `aux-crate:dep1=dep1.rs`, `aux-crate:dep2=dep2.rs`, `aux-crate:dep3=dep3.rs`, `aux-crate:dep4=dep4.rs`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `aux-crate:dep1=dep1.rs`, `aux-crate:dep2=dep2.rs`, `aux-crate:dep3=dep3.rs`, `aux-crate:dep4=dep4.rs`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![deny(rustdoc::broken_intra_doc_links)`. The file has 26 lines, giving a compact UI-test surface for golden-output review.
