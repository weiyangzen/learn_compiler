# Research: sources/rust/tests/rustdoc-html/extern/auxiliary/panic-item.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/auxiliary/panic-item.rs` is a small Rust crate or auxiliary crate named by `panic-item` with 18 source lines and 1 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_type = "lib"]`, `#![no_std]`, `#![feature(lang_items)]`, `#[panic_handler]`, `#[lang = "eh_personality"]`.
Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: no-prefer-dynamic=1.
Representative checks: `//@ no-prefer-dynamic`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `use core::panic::PanicInfo`
- `use core::sync::atomic::{self, Ordering}`
- unstable feature gate `lang_items`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `no-prefer-dynamic` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
