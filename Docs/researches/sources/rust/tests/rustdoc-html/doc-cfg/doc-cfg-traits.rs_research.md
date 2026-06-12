# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-traits.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-traits.rs` is a small Rust crate or auxiliary crate named by `doc-cfg-traits` with 125 source lines and 42 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "myrmecophagous"]`, `#![feature(doc_cfg, associated_type_defaults)]`, `#[doc(cfg(feature = "zibib"))]`, `#[doc(cfg(feature = "poriform"))]`, `#[doc(cfg(feature = "ethopoeia"))]`, `#[doc(cfg(feature = "lea"))]`, `#[doc(cfg(feature = "unit"))]`, `#[doc(cfg(feature = "jurisconsult"))]`, `#[doc(cfg(feature = "lithomancy"))]`, `#[doc(cfg(feature = "boodle"))]`, ... .
Public surface under test: `struct Ultimogeniture`, `struct Quarter`, `trait Lea`, `trait Vortoscope`, `trait Jurisconsult`.
Implementation blocks under test: `impl Vortoscope for T`, `impl Vortoscope for ()`, `impl Jurisconsult for T`, `impl Jurisconsult for ()`, `impl Vortoscope for Ultimogeniture`, `impl Jurisconsult for Ultimogeniture`, `impl Copy for Ultimogeniture`, `impl Vortoscope for Quarter`, `impl Jurisconsult for Quarter`, `impl Copy for Quarter`.
Rustdoc-test directives: count=5, has=5, matches=32.
Representative checks: `//@ has 'myrmecophagous/index.html'`; `//@ count - '//*[@class="stab portability"]' 2`; `//@ matches - '//*[@class="stab portability"]' '^jurisconsult$'`; `//@ matches - '//*[@class="stab portability"]' '^quarter$'`; `//@ has 'myrmecophagous/trait.Vortoscope.html'`; `//@ count - '//*[@class="stab portability"]' 6`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `doc_cfg, associated_type_defaults`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `count` 5, `has` 5, `matches` 32.
Observed generated pages include: `myrmecophagous/index.html`, `myrmecophagous/trait.Vortoscope.html`, `myrmecophagous/trait.Jurisconsult.html`, `myrmecophagous/struct.Ultimogeniture.html`, `myrmecophagous/struct.Quarter.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
