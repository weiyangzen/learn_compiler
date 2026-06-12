# Research: sources/rust/tests/rustdoc-html/inline_cross/dyn_trait.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/dyn_trait.rs` is a small Rust crate or auxiliary crate named by `dyn-trait` with 146 source lines and 82 rustdoc test directives.

Source comments/doc comments identify the local concern as: In each test case, we include the trailing semicolon to ensure that nothing extra comes / after the type like an unwanted outlives-bound. / Below we check if we correctly elide trait-object lifetime bounds if they coincide with their / default (known as "object lifetime default" or "default trait object lifetime"). / NB: It might seem counterintuitive to display the explicitly elided lifetime `'_` here instead of.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "user"]`.
Public surface under test: `re-export dyn_trait::Ty0`, `re-export dyn_trait::Ty1`, `re-export dyn_trait::Ty2`, `re-export dyn_trait::Ty3`, `re-export dyn_trait::late_bound_wrapped_elided as lbwel`, `re-export dyn_trait::late_bound_wrapped_late0 as lbwl0`, `re-export dyn_trait::late_bound_wrapped_defaulted0 as lbwd0`, `re-export dyn_trait::EarlyBoundWrappedDefaulted0`, `re-export dyn_trait::EarlyBoundWrappedDefaulted1`, `re-export dyn_trait::EarlyBoundWrappedEarly`, `re-export dyn_trait::EarlyBoundWrappedStatic`, `re-export dyn_trait::late_bound_wrapped_defaulted1 as lbwd1`, `re-export dyn_trait::late_bound_wrapped_late1 as lbwl1`, `re-export dyn_trait::late_bound_wrapped_early as lbwe`, `re-export dyn_trait::elided_bound_wrapped_defaulted as ebwd`, `re-export dyn_trait::StaticBoundWrappedDefaulted0`, `re-export dyn_trait::StaticBoundWrappedDefaulted1`, `re-export dyn_trait::AmbiguousBoundWrappedEarly0`, `re-export dyn_trait::AmbiguousBoundWrappedEarly1`, `re-export dyn_trait::AmbiguousBoundWrappedStatic`.
Rustdoc-test directives: aux-crate:dyn_trait=dyn_trait.rs=1, edition:2021=1, has=80.
Representative checks: `//@ aux-crate:dyn_trait=dyn_trait.rs`; `//@ edition:2021`; `//@ has user/type.Ty0.html`; `//@ has - '//*[@class="rust item-decl"]//code' "dyn for<'any> FnOnce(&'any str) -> bool;"`; `//@ has user/type.Ty1.html`; `//@ has - '//*[@class="rust item-decl"]//code' "dyn Display + 'obj;"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-crate:dyn_trait=dyn_trait.rs`
- `//@ edition:2021`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

Directive mix: `aux-crate:dyn_trait=dyn_trait.rs` 1, `edition:2021` 1, `has` 80.
Observed generated pages include: `user/type.Ty0.html`, `user/type.Ty1.html`, `user/type.Ty2.html`, `user/type.Ty3.html`, `user/fn.lbwel.html`, `user/fn.lbwl0.html`, `user/fn.lbwd0.html`, `user/type.EarlyBoundWrappedDefaulted0.html`, `user/type.EarlyBoundWrappedDefaulted1.html`, `user/type.EarlyBoundWrappedEarly.html`, `user/type.EarlyBoundWrappedStatic.html`, `user/fn.lbwd1.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
