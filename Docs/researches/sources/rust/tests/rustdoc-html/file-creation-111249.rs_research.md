# Research: sources/rust/tests/rustdoc-html/file-creation-111249.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/file-creation-111249.rs` is a small Rust crate or auxiliary crate named by `file-creation-111249` with 52 source lines and 14 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/111249 / 'struct.Bar.html', 'trait.Sized.html', 'trait.MetaSized.html', 'trait.PointeeSized.html']" / The following five should not fail! / FIXME: Should be `@!has`: https://github.com/rust-lang/rust/issues/111249.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(no_core)]`, `#![feature(lang_items)]`, `#![no_core]`, `#[lang = "pointee_sized"]`, `#[lang = "meta_sized"]`, `#[lang = "sized"]`, `#[doc(hidden)]`, `#[doc(hidden)]`, `#[doc(inline)]`.
Public surface under test: `struct Bar`, `trait PointeeSized`, `trait MetaSized`, `trait Sized`, `trait Foo`, `trait HiddenFoo`, `module hidden`, `module inner`, `module inner_hidden`, `re-export hidden::inner as visible`.
Implementation blocks under test: `impl visible::Foo for Bar`.
Rustdoc-test directives: !has=4, count=1, files=4, has=4, matchesraw=1.
Representative checks: `//@ files "foo" "['all.html', 'visible', 'index.html', 'sidebar-items.js', 'hidden', \`; `//@ files "foo/visible" "['trait.Foo.html', 'index.html', 'sidebar-items.js']"`; `//@ files "foo/hidden" "['inner']"`; `//@ files "foo/hidden/inner" "['trait.Foo.html']"`; `//@ !has 'foo/hidden/index.html'`; `//@ !has 'foo/hidden/inner/index.html'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `no_core`
- unstable feature gate `lang_items`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 4, `count` 1, `files` 4, `has` 4, `matchesraw` 1.
Observed generated pages include: `all.html`, `index.html`, `trait.Foo.html`, `foo/hidden/index.html`, `foo/hidden/inner/index.html`, `foo/hidden/inner/trait.Foo.html`, `../../../foo/visible/trait.Foo.html`, `foo/hidden/inner/inner_hidden/index.html`, `foo/hidden/inner/inner_hidden/trait.HiddenFoo.html`, `foo/visible/index.html`, `foo/visible/trait.Foo.html`, `foo/struct.Bar.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
