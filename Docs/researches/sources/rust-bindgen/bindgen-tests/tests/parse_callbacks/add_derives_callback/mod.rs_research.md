# Research: sources/rust-bindgen/bindgen-tests/tests/parse_callbacks/add_derives_callback/mod.rs

## Purpose
This Rust source supports bindgen parse callback behavior in the bindgen test suite. It contains 92 lines and operates on the Rust side of the fixture harness rather than defining a C/C++ input header.

## Important APIs/Data Structures
Imports include `bindgen::callbacks::{DeriveInfo, ParseCallbacks}`, `bindgen::{Bindings, Builder}`, `std::path::{Path, PathBuf}`. Primary structs are `AddDerivesCallback`. Functions include `new`, `add_derives`, `write_bindings_to_string`, `make_builder`, `test_add_derives_callback_dedupe`, `test_add_derives_callback`. Test entry points include `test_add_derives_callback_dedupe`, `test_add_derives_callback`. Important impl blocks include `ParseCallbacks for AddDerivesCallback`.

## Control Flow
Control starts in the test functions or public helpers, configures bindgen or quickcheck state, and then validates generated behavior. Bindgen `Builder` instances are configured with headers, parse callbacks, and generation options before assertions compare callback output. 

## Dependencies
Rust dependencies visible in this file are `bindgen::callbacks::{DeriveInfo, ParseCallbacks}`, `bindgen::{Bindings, Builder}`, `std::path::{Path, PathBuf}`. It depends on bindgen's public builder and callback APIs.

## Integration Points
`sources/rust-bindgen/bindgen-tests/tests/parse_callbacks/add_derives_callback/mod.rs` is compiled as part of bindgen's Rust test support. It integrates by either registering parse callbacks with bindgen, generating synthetic C headers, or exposing a command-line/test entry point for the quickchecking harness.

## Risks
The test code intentionally panics on unexpected callback names or generation failures, which is useful for tests but not reusable library behavior.

## Test/Build Signals
Inline Rust tests provide direct signals: `test_add_derives_callback_dedupe`, `test_add_derives_callback`. Successful `Builder::generate()` calls confirm that bindgen accepts the fixture headers and callbacks.
