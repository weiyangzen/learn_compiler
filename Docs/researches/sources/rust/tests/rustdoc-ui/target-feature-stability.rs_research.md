# Research: sources/rust/tests/rustdoc-ui/target-feature-stability.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on target feature stability. The file contains 4 documentation-comment lines, so rustdoc parsing of comments is central to the case. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `trait PointeeSized`, `trait MetaSized`, `trait Sized`, `fn fun1`, `fn fun2`.
Attributes shape the test surface: `#![crate_type = "lib"`, `#![feature(no_core, lang_items)`, `#![feature(arm_target_feature)`, `#![no_core`, `#[lang = "pointee_sized"`, `#[lang = "meta_sized"`, `#[lang = "sized"`, `#[target_feature(enable = "fp-armv8")`, `#[target_feature(enable = "soft-float")`.
Representative first code token: `#[lang = "pointee_sized"]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`trait PointeeSized`, `trait MetaSized`, `trait Sized`, `fn fun1`, `fn fun2`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`, `revisions: arm aarch64`, `[arm] compile-flags: --target armv7-unknown-linux-gnueabihf`, `[arm] needs-llvm-components: arm`, `[aarch64] compile-flags: --target aarch64-unknown-none-softfloat`, `[aarch64] needs-llvm-components: aarch64`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#![crate_type = "lib"`, `#![feature(no_core, lang_items)`, `#![feature(arm_target_feature)`, `#![no_core`, `#[lang = "pointee_sized"`, `#[lang = "meta_sized"`, `#[lang = "sized"`, `#[target_feature(enable = "fp-armv8")`, plus 1 more. The file has 34 lines, giving a compact UI-test surface for golden-output review.
