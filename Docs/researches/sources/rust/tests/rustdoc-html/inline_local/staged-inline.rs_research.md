# Research: sources/rust/tests/rustdoc-html/inline_local/staged-inline.rs

## Purpose

This rustdoc HTML fixture checks local inlining and re-export behavior within the same crate, including hidden imports and public API paths.

The file `sources/rust/tests/rustdoc-html/inline_local/staged-inline.rs` is a small Rust crate or auxiliary crate named by `staged-inline` with 47 source lines and 12 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/135078 / https://github.com/rust-lang/rust/issues/137141.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(staged_api)]`, `#![stable(feature = "v1", since="1.0.0")]`, `#[stable(feature = "v1", since="1.0.0")]`, `#[stable(feature = "core_ffi", since="1.99.0")]`, `#[stable(feature = "v1", since = "1.0.0")]`, `#[doc(inline)]`, `#[stable(feature = "futures_api", since = "1.36.0")]`, `#[doc(inline)]`, `#[stable(feature = "futures_api", since = "1.36.0")]`, ... .
Public surface under test: `struct CStr`, `module ffi`, `module task`, `module core`, `module ready`, `re-export ffi::CStr`, `re-export core::task::*`.
Rustdoc-test directives: !has=4, has=8.
Representative checks: `//@ has "foo/ffi/struct.CStr.html" "//span[@class='sub-heading']/span[@class='since']" "1.99.0"`; `//@ !has - "//span[@class='sub-heading']/span[@class='since']" "1.0.0"`; `//@ has "foo/struct.CStr.html" "//span[@class='sub-heading']/span[@class='since']" "1.0.0"`; `//@ !has - "//span[@class='sub-heading']/span[@class='since']" "1.99.0"`; `//@ has "foo/task/index.html" "//span[@class='sub-heading']/span[@class='since']" "1.36.0"`; `//@ !has - "//span[@class='sub-heading']/span[@class='since']" "1.0.0"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- unstable feature gate `staged_api`

## Integration Points

It integrates with local import resolution, inlining heuristics, `#[doc(inline/no_inline/hidden)]`, and public API page generation.

## Risks

Local inline tests are sensitive to import visibility, glob expansion, hidden re-exports, and canonical path selection.

## Test/Build Signals

Directive mix: `!has` 4, `has` 8.
Observed generated pages include: `foo/ffi/struct.CStr.html`, `foo/struct.CStr.html`, `foo/task/index.html`, `foo/task/ready/index.html`, `foo/core/index.html`, `foo/core/task/index.html`, `foo/core/task/ready/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
