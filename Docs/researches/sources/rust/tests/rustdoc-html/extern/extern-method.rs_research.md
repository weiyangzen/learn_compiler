# Research: sources/rust/tests/rustdoc-html/extern/extern-method.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/extern-method.rs` is a small Rust crate or auxiliary crate named by `extern-method` with 20 source lines and 8 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(unboxed_closures)]`.
Public surface under test: `trait Foo`, `trait Bar`, `re-export foo::Foo`.
Rustdoc-test directives: aux-build:rustdoc-extern-method.rs=1, has=6, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-extern-method.rs`; `//@ ignore-cross-compile`; `//@ has extern_method/trait.Foo.html //pre "pub trait Foo"`; `//@ has - '//*[@id="tymethod.foo"]//h4[@class="code-header"]' 'extern "rust-call" fn foo'`; `//@ has - '//*[@id="method.foo_"]//h4[@class="code-header"]' 'extern "rust-call" fn foo_'`; `//@ has extern_method/trait.Bar.html //pre "pub trait Bar"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-build:rustdoc-extern-method.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_extern_method`
- unstable feature gate `unboxed_closures`

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

Directive mix: `aux-build:rustdoc-extern-method.rs` 1, `has` 6, `ignore-cross-compile` 1.
Observed generated pages include: `extern_method/trait.Foo.html`, `extern_method/trait.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
