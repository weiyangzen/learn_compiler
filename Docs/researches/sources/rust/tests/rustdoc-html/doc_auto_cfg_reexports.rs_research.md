# Research: sources/rust/tests/rustdoc-html/doc_auto_cfg_reexports.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc_auto_cfg_reexports.rs` is a small Rust crate or auxiliary crate named by `doc-auto-cfg-reexports` with 36 source lines and 7 rustdoc test directives.

Source comments/doc comments identify the local concern as: Checks that `cfg` are correctly applied on inlined reexports. / Check with `std` item. / 'Available on non-crate feature moustache only.' / Check with local item. / 'Available on non-crate feature pistache only.'.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`, `#![feature(doc_cfg)]`, `#[cfg(not(feature = "moustache"))]`, `#[cfg(not(feature = "pistache"))]`, `#[cfg(not(feature = "pistache"))]`.
Public surface under test: `function blabla`, `struct B`, `module pub_sub_mod`, `re-export std::cell::RefCell as C`, `re-export crate::x::B`, `re-export self::blabla as another`.
Rustdoc-test directives: count=1, has=6.
Representative checks: `//@ has 'foo/index.html' '//*[@class="stab portability"]' 'Non-moustache'`; `//@ has 'foo/struct.C.html' '//*[@class="stab portability"]' \`; `//@ has 'foo/index.html' '//*[@class="stab portability"]' 'Non-pistache'`; `//@ has 'foo/struct.B.html' '//*[@class="stab portability"]' \`; `//@ has 'foo/pub_sub_mod/index.html'`; `//@ count - '//*[@class="stab portability"]' 1`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `count` 1, `has` 6.
Observed generated pages include: `foo/index.html`, `foo/struct.C.html`, `foo/struct.B.html`, `foo/pub_sub_mod/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
