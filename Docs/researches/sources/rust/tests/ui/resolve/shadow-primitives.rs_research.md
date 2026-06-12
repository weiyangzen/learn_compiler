# Research: sources/rust/tests/ui/resolve/shadow-primitives.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `shadow primitives`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: const/static `i32`, const/static `i64`, fn `u8`, fn `f`, enum `u32`, struct `u64`, trait `bool`, const/static `i32_`, const/static `i64_`, fn `u8_`, fn `f_`, type `u16_`, enum `u32_`, struct `u64_`, trait `bool_`, trait `isize_`, type `isize`, fn `usize`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 91 physical lines, 79 nonblank lines, 6 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#![allow(unused_variables)]`; `#![allow(unused_imports)]`; `#![allow(non_upper_case_globals)]`; `#![allow(non_camel_case_types)]`; `#![allow(deprecated, deprecated_in_future)]`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `@ aux-build:i8.rs`, `extern crate i8`, `use std::string as i16`, `mod char {`, `mod char_ {}`, `mod str {`, `use super::{`, `mod reuse {`, `use std::mem::size_of`, `use std::string::String as i16`, `mod guard {`, `use std::u8`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/shadow-primitives.rs`. Its `aux-build` directive links it to a companion crate during the test build.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass; #![allow(dead_code)]; #![allow(unused_variables)]; #![allow(unused_imports)]; #![allow(non_upper_case_globals)]; #![allow(non_camel_case_types)]; #![allow(deprecated, deprecated_in_future)]; @ aux-build:i8.rs. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
