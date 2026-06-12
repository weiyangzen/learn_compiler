# Research: sources/rust/tests/rustdoc-html/inline_cross/fn-ptr-ty.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/fn-ptr-ty.rs` is a small Rust crate or auxiliary crate named by `fn-ptr-ty` with 13 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: Make sure that we print the higher-ranked parameters of cross-crate function pointer types. / They should be rendered exactly as the user wrote it, i.e., in source order and with unused / parameters present, not stripped. / "for<'z, 'a, '_unused> fn(&'z for<'b> fn(&'b str), &'a ()) -> &'a ();".

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export fn_ptr_ty::F`.
Rustdoc-test directives: aux-crate:fn_ptr_ty=fn-ptr-ty.rs=1, edition:=1, has=2.
Representative checks: `//@ aux-crate:fn_ptr_ty=fn-ptr-ty.rs`; `//@ edition: 2021`; `//@ has user/type.F.html`; `//@ has - '//*[@class="rust item-decl"]//code' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

## Dependencies

- `//@ aux-crate:fn_ptr_ty=fn-ptr-ty.rs`
- `//@ edition: 2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:fn_ptr_ty=fn-ptr-ty.rs` 1, `edition:` 1, `has` 2.
Observed generated pages include: `user/type.F.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
