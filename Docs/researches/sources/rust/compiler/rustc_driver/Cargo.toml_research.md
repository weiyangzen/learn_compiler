# Research: sources/rust/compiler/rustc_driver/Cargo.toml

## Purpose

This manifest defines the public `rustc_driver` crate as a dylib wrapper around `rustc_driver_impl`, allowing the implementation crate to compile separately while this crate exposes the expected driver interface.

## Important APIs/Data Structures

The package is named `rustc_driver`, version `0.0.0`, edition `2024`. The library crate type is `dylib`. Runtime dependency is `rustc_driver_impl`; build dependency is `rustc_windows_rc`.

## Control Flow

Cargo uses this manifest to build a dynamic library and run `build.rs` before compiling. The source crate itself re-exports `rustc_driver_impl`, so dependency resolution is the primary behavior here.

## Dependencies

The only normal dependency is the sibling path crate `../rustc_driver_impl`. The build script depends on `../rustc_windows_rc` for Windows resource generation.

## Integration Points

This crate is the named external surface for consumers expecting `rustc_driver`, while implementation remains in `rustc_driver_impl`. The dylib crate type also matters for bootstrap and dynamic linking behavior.

## Risks

Changing crate type or dependency shape can affect rustc linking, bootstrap ordering, and external tooling that imports `rustc_driver`. Build dependency changes must stay aligned with `build.rs`.

## Test/Build Signals

Build signals are successful Cargo resolution, successful Windows-resource build script execution where applicable, and successful re-export of `rustc_driver_impl`.
