# Research: sources/rust/tests/rustdoc-html/intra-doc/extern-type.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/extern-type.rs` is a small Rust crate or auxiliary crate named by `extern-type` with 38 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: 'href="foreigntype.ExternType.html#method.f"' / 'href="foreigntype.ExternType.html#method.test"' / 'href="foreigntype.ExternType.html#method.g"' / See also [ExternType::f] / See also [ExternType::test].

## Important APIs/Data Structures

Crate/item attributes: `#![feature(extern_types)]`.
Public surface under test: `function f`, `function links_to_extern_type`, `trait T`, `trait G`, `type alias ExternType`.
Implementation blocks under test: `impl ExternType`, `impl T for ExternType`, `impl G<usize> for ExternType`.
Rustdoc-test directives: has=1, hasraw=3.
Representative checks: `//@ has 'extern_type/foreigntype.ExternType.html'`; `//@ hasraw 'extern_type/fn.links_to_extern_type.html' \`; `//@ hasraw 'extern_type/fn.links_to_extern_type.html' \`; `//@ hasraw 'extern_type/fn.links_to_extern_type.html' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `extern_types`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 1, `hasraw` 3.
Observed generated pages include: `extern_type/foreigntype.ExternType.html`, `extern_type/fn.links_to_extern_type.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
