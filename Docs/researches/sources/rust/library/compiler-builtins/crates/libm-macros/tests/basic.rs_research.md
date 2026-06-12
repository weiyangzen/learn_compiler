# Research: sources/rust/library/compiler-builtins/crates/libm-macros/tests/basic.rs

## Purpose

This integration test verifies the main `for_each_function!` macro shapes compile and produce expected selections and generated metadata.

## Important APIs/Data Structures

The test defines callback macros `basic`, `basic_no_extra`, `specified_types`, `skip_f16_f128`, and `fn_extra_expansion`. It uses emitted fields such as `CFn`, `RustFn`, `RustArgs`, `RustRet`, `path`, `attrs`, `extra`, and `fn_extra`.

## Control Flow

Compile-time test modules invoke `for_each_function!` with full type emission, no extras, `only`, and selected type emission. Runtime tests collect expanded function names into vectors to assert f16/f128 skipping and group expansion behavior for `ALL_F16`, `ALL_F32`, `ALL_F64`, `ALL_F128`, and `ALL_BUILTINS`.

## Dependencies

The test depends on `libm-macros`, nightly `f16` and `f128` features, and cfg allowances for platform-specific MinGW exclusion.

## Integration Points

It validates macro integration from a downstream crate perspective, making sure generated items are valid when used inside modules and functions.

## Risks

Because much of the test is compile-time shape validation, it may miss semantic errors in emitted paths that are not called. It also filters some `_r` functions while checking suffix groups, which leaves nuanced base-name behavior to other tests.

## Test/Build Signals

The primary signal is `cargo test -p libm-macros --test basic`; successful compilation is itself a major assertion for callback field syntax.
