# Research: sources/rust/tests/rustdoc-ui/not-wf-ambiguous-normalization.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on not wf ambiguous normalization. The scenario is regression-oriented and primarily guards against internal compiler errors.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `trait Allocator`, `type Buffer`, `struct DefaultAllocator`, `impl <anonymous impl>`, `type A`, `fn foo`, `fn main`.
Attributes shape the test surface: `#![feature(type_alias_impl_trait)`.
Representative first code token: `trait Allocator {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`trait Allocator`, `type Buffer`, `struct DefaultAllocator`, `impl <anonymous impl>`, `type A`, `fn foo`, `fn main`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `compile-flags: -Znormalize-docs`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![feature(type_alias_impl_trait)`. The file has 25 lines, giving a compact UI-test surface for golden-output review.
