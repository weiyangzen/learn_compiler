# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/rint.rs

## Purpose

Provides generic round-to-integral-exact operation.

## Important APIs/Data Structures

`rint_status<F>`

## Control Flow

uses the `toint` add/subtract trick to round according to the effective nearest mode, preserves signed zero, and reports `INEXACT` when the rounded value differs

## Dependencies

Depends on `Float arithmetic, `FpResult`, `Status`, and `force_eval!` on x87`.

## Integration Points

public rint wrappers and wasm/aarch64/i586 architecture paths

## Risks

x87 excess precision requires forced storage; non-default rounding modes are not modeled by Rust

## Test/Build Signals

covered by wrapper/arch builds and any consumers of `rint_status`; no local tests appear here
