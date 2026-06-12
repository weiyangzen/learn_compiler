# Research: sources/rust/tests/rustdoc-html/intra-doc/associated-defaults.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/associated-defaults.rs` is a small Rust crate or auxiliary crate named by `associated-defaults` with 27 source lines and 4 rustdoc test directives.

Source comments/doc comments identify the local concern as: Link to [UsesDefaults::T] and [UsesDefaults::f] / Link to [OverridesDefaults::T] and [OverridesDefaults::f].

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`, `#![feature(associated_type_defaults)]`.
Public surface under test: `struct UsesDefaults`, `struct OverridesDefaults`, `trait TraitWithDefault`.
Implementation blocks under test: `impl TraitWithDefault for UsesDefaults`, `impl TraitWithDefault for OverridesDefaults`.
Rustdoc-test directives: has=4.
Representative checks: `//@ has 'associated_defaults/struct.UsesDefaults.html' '//a[@href="struct.UsesDefaults.html#associatedtype.T"]' 'UsesDefaults::T'`; `//@ has 'associated_defaults/struct.UsesDefaults.html' '//a[@href="struct.UsesDefaults.html#method.f"]' 'UsesDefaults::f'`; `//@ has 'associated_defaults/struct.OverridesDefaults.html' '//a[@href="struct.OverridesDefaults.html#associatedtype.T"]' 'OverridesDefaults::T'`; `//@ has 'associated_defaults/struct.OverridesDefaults.html' '//a[@href="struct.OverridesDefaults.html#method.f"]' 'OverridesDefaults::f'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `associated_type_defaults`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `has` 4.
Observed generated pages include: `associated_defaults/struct.UsesDefaults.html`, `struct.UsesDefaults.html`, `associated_defaults/struct.OverridesDefaults.html`, `struct.OverridesDefaults.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
