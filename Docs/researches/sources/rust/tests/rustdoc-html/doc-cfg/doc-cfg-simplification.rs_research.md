# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-simplification.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg-simplification.rs` is a small Rust crate or auxiliary crate named by `doc-cfg-simplification` with 183 source lines and 68 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "globuliferous"]`, `#![feature(doc_cfg)]`, `#[doc(cfg(feature = "ratel"))]`, `#[doc(cfg(feature = "zoonosology"))]`, `#[doc(cfg(feature = "yusho"))]`, `#[doc(cfg(feature = "nunciative"))]`, `#[doc(cfg(feature = "thionic"))]`, `#[doc(cfg(feature = "zincic"))]`, `#[doc(cfg(feature = "rutherford"))]`, `#[doc(cfg(feature = "cosmotellurian"))]`, ... .
Public surface under test: `function ovicide`, `function zoonosology`, `function uxoricide`, `function fuero`, `function trabeculated`, `function xanthocomic`, `struct Eventration`, `struct Zincic`, `enum Cosmotellurian`, `trait Gnotobiology`, `trait Aposiopesis`, `type alias Wrick`, `type alias Thionic`, `constant DIAGRAPHICS`, `constant YUSHO`, `constant MAMELLE`, `constant PALAEOPHILE`, `constant BRACHIFEROUS`, `constant WHOSOEVER`, `static KEYBUGLE`.
Implementation blocks under test: `impl Cosmotellurian`, `impl Cosmotellurian`.
Rustdoc-test directives: count=15, has=15, matches=38.
Representative checks: `//@ has 'globuliferous/index.html'`; `//@ count - '//*[@class="stab portability"]' 1`; `//@ matches - '//*[@class="stab portability"]' '^ratel$'`; `//@ has 'globuliferous/ratel/index.html'`; `//@ count - '//*[@class="stab portability"]' 8`; `//@ matches - '//*[@class="stab portability"]' 'crate feature ratel'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `doc_cfg`

## Integration Points

It integrates with rustdoc's clean pass for cfg attributes, the HTML renderer's portability badges, target-feature synthesis, and the compiletest `rustdoc-html` directive runner.

## Risks

Portability wording and condition simplification are sensitive to rustdoc's cfg expression normalization, target-specific metadata, and feature-gate behavior.

## Test/Build Signals

Directive mix: `count` 15, `has` 15, `matches` 38.
Observed generated pages include: `globuliferous/index.html`, `globuliferous/ratel/index.html`, `globuliferous/ratel/fn.ovicide.html`, `globuliferous/ratel/fn.zoonosology.html`, `globuliferous/ratel/constant.DIAGRAPHICS.html`, `globuliferous/ratel/constant.YUSHO.html`, `globuliferous/ratel/static.KEYBUGLE.html`, `globuliferous/ratel/static.NUNCIATIVE.html`, `globuliferous/ratel/type.Wrick.html`, `globuliferous/ratel/type.Thionic.html`, `globuliferous/ratel/struct.Eventration.html`, `globuliferous/ratel/struct.Zincic.html`, ... .
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
