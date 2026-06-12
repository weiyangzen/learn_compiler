# Research: sources/rust/tests/rustdoc-html/inherent-projections.rs

## Purpose

This rustdoc HTML fixture targets a focused rendering or regression behavior in generated documentation.

The file `sources/rust/tests/rustdoc-html/inherent-projections.rs` is a small Rust crate or auxiliary crate named by `inherent-projections` with 45 source lines and 8 rustdoc test directives.

Source comments/doc comments identify the local concern as: Make sure we handle bound vars correctly. / ///////////////////////////////////// / FIXME(inherent_associated_types): Below we link to `Proj` but we should link to `Proj-1`. / The current test checks for the buggy behavior for demonstration purposes..

## Important APIs/Data Structures

Crate/item attributes: `#![feature(inherent_associated_types)]`, `#![allow(incomplete_features)]`.
Public surface under test: `function create`, `function user`, `function test`, `struct Owner`, `struct Carrier`, `struct Parametrized`, `type alias Metadata`, `type alias Focus`, `type alias Proj`.
Implementation blocks under test: `impl Owner`, `impl Carrier<'a>`, `impl Parametrized<bool>`, `impl Parametrized<i32>`.
Rustdoc-test directives: !has=1, has=7.
Representative checks: `//@ has 'inherent_projections/fn.create.html'`; `//@ has - '//pre[@class="rust item-decl"]' "create() -> Owner::Metadata"`; `//@ has - '//pre[@class="rust item-decl"]//a[@class="associatedtype"]/@href' 'struct.Owner.html#associatedtype.Metadata'`; `//@ has 'inherent_projections/fn.user.html' '//pre[@class="rust item-decl"]' "user(_: for<'a> fn(Carrier<'a>::Focus))"`; `//@ has 'inherent_projections/fn.test.html'`; `//@ has - '//pre[@class="rust item-decl"]' "test(_: Parametrized<i32>::Proj)"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `inherent_associated_types`

## Integration Points

It integrates with the compiletest rustdoc-html harness and the specific rustdoc renderer subsystem named by the file path or regression issue.

## Risks

This regression test is sensitive to the exact generated HTML shape, CSS classes, ids, and rustdoc text normalization asserted by the directives.

## Test/Build Signals

Directive mix: `!has` 1, `has` 7.
Observed generated pages include: `inherent_projections/fn.create.html`, `struct.Owner.html`, `inherent_projections/fn.user.html`, `inherent_projections/fn.test.html`, `struct.Parametrized.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
