# Research: sources/rust/library/compiler-builtins/crates/musl-math-sys/src/lib.rs

## Purpose

This Rust library declares FFI bindings to the prefixed musl math archive and exposes safe wrapper functions for tests and benchmarks.

## Important APIs/Data Structures

The `functions!` macro declares `unsafe extern "C"` functions with `musl_` prefixes and generates same-name safe wrappers. The test-only `CallTest` trait provides minimal callability checks for supported signatures. The exported wrappers cover f32/f64 math, Bessel, gamma, parsing `nan`, scaling, and pointer-output functions.

## Control Flow

Macro expansion creates extern declarations, public wrappers that call them, and per-function tests. Tests instantiate `CallTest` for each function signature and call the wrappers with dummy values and temporary out-parameters.

## Dependencies

Dependencies are `std::ffi::{c_char, c_int, c_long}`, the static library emitted by `build.rs`, and optional dev linkage against `libm` through the manifest.

## Integration Points

This crate is consumed by `libm-test`, `util`, and benchmarks as the musl baseline. Function names are referenced by `libm_macros::for_each_function!` using `musl_math_sys::MACRO_FN_NAME` substitutions.

## Risks

The wrapper macro treats all functions as safe, but `nan` and `nanf` take raw pointers and are explicitly marked with a FIXME because safe exposure may be unsound. Any signature mismatch with C is undefined behavior.

## Test/Build Signals

Unit tests verify linkability and basic callability. Stronger signals come from libm-test comparisons that validate wrapper results against libm outputs.
