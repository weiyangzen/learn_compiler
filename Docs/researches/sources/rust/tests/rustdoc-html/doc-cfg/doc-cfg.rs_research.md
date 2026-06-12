# Research: sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg.rs

## Purpose

This rustdoc HTML fixture exercises `#[doc(cfg(...))]`, `doc_auto_cfg`, target features, and inherited portability annotations in generated documentation.

The file `sources/rust/tests/rustdoc-html/doc-cfg/doc-cfg.rs` is a small Rust crate or auxiliary crate named by `doc-cfg` with 101 source lines and 27 rustdoc test directives.

Source comments/doc comments identify the local concern as: '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' \ / 'Available on Unix only.' / '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' \ / 'Available on Unix only.' / '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' \.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(doc_cfg)]`, `#[doc(cfg(unix))]`, `#[doc(cfg(target_arch = "arm"))]`, `#[doc(cfg(target_arch = "arm"))]`, `#[doc(cfg(target_os = "wasi"))]`, `#[doc(cfg(target_arch = "wasm32"))]`, `#[doc(cfg(target_arch = "wasm32"))]`, `#[target_feature(enable = "avx")]`, `#[doc(cfg(target_feature = "avx"))]`, `#[doc(cfg(x))]`, ... .
Public surface under test: `function unix_only_function`, `function wasi_only_function`, `function uses_target_feature`, `function uses_cfg_target_feature`, `function multiple_attrs`, `struct Portable`, `trait ArmOnly`, `trait Wasm32Only`, `module unix_only`, `module wasi_only`.
Implementation blocks under test: `impl ArmOnly for super::Portable`, `impl Wasm32Only for super::Portable`.
Rustdoc-test directives: !has=1, count=6, has=17, matches=3.
Representative checks: `//@ has doc_cfg/struct.Portable.html`; `//@ !has - '//*[@id="main-content"]/*[@class="item-info"]/*[@class="stab portability"]' ''`; `//@ has - '//*[@id="method.unix_and_arm_only_function"]' 'fn unix_and_arm_only_function()'`; `//@ has - '//*[@class="stab portability"]' 'Available on Unix and ARM only.'`; `//@ has - '//*[@id="method.wasi_and_wasm32_only_function"]' 'fn wasi_and_wasm32_only_function()'`; `//@ has - '//*[@class="stab portability"]' 'Available on WASI and WebAssembly only.'`.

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

Directive mix: `!has` 1, `count` 6, `has` 17, `matches` 3.
Observed generated pages include: `doc_cfg/struct.Portable.html`, `doc_cfg/unix_only/index.html`, `doc_cfg/unix_only/fn.unix_only_function.html`, `doc_cfg/unix_only/trait.ArmOnly.html`, `doc_cfg/wasi_only/index.html`, `doc_cfg/wasi_only/fn.wasi_only_function.html`, `doc_cfg/wasi_only/trait.Wasm32Only.html`, `doc_cfg/index.html`, `doc_cfg/fn.uses_target_feature.html`, `doc_cfg/fn.uses_cfg_target_feature.html`, `doc_cfg/fn.multiple_attrs.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
