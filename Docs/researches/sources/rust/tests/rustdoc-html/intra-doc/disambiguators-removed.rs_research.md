# Research: sources/rust/tests/rustdoc-html/intra-doc/disambiguators-removed.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/disambiguators-removed.rs` is a small Rust crate or auxiliary crate named by `disambiguators-removed` with 51 source lines and 17 rustdoc test directives.

Source comments/doc comments identify the local concern as: first try backticks / Trait: [`trait@Name`], fn: [`fn@Name`], [`Name`][`macro@Name`] / fn: [`Name()`], macro: [`Name!`] / Now make sure that backticks aren't added if they weren't already there / [fn@Name].

## Important APIs/Data Structures

Crate/item attributes: `#![deny(rustdoc::broken_intra_doc_links)]`, `#[allow(non_snake_case)]`, `#[macro_export]`.
Public surface under test: `function Name`, `struct AtDisambiguator`, `struct SymbolDisambiguator`, `trait Name`, `macro Name`.
Rustdoc-test directives: !has=1, has=16.
Representative checks: `//@ has disambiguators_removed/struct.AtDisambiguator.html`; `//@ has - '//a[@href="trait.Name.html"][code]' "Name"`; `//@ has - '//a[@href="fn.Name.html"][code]' "Name"`; `//@ has - '//a[@href="macro.Name.html"][code]' "Name"`; `//@ has disambiguators_removed/struct.SymbolDisambiguator.html`; `//@ has - '//a[@href="fn.Name.html"][code]' "Name()"`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `!has` 1, `has` 16.
Observed generated pages include: `disambiguators_removed/struct.AtDisambiguator.html`, `trait.Name.html`, `fn.Name.html`, `macro.Name.html`, `disambiguators_removed/struct.SymbolDisambiguator.html`, `disambiguators_removed/trait.Name.html`, `disambiguators_removed/fn.Name.html`, `disambiguators_removed/macro.Name.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
