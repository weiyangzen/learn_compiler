# Research: sources/rustc_codegen_gcc/tests/no_builtins/no_builtins.rs

## Purpose

This library fixture checks that GCC builtin recognition must not rewrite a byte-setting loop into `memset` for this crate configuration.

## Important APIs and Data Structures

Important items are `set_bytes`, raw pointer arithmetic, a byte write loop, `#[no_mangle]`, `#[inline(never)]`, and the presence or absence of `#![no_builtins]`.

## Control Flow

`set_bytes` computes `end = s.add(n)` and loops while `s < end`, writing `c` and advancing the pointer.

## Dependencies

It depends on no-std library compilation, raw pointer codegen, backend optimization settings, and object-file inspection by the no-builtins test mode.

## Integration Points

It integrates as a paired positive/negative test for the backend's handling of Rust's `no_builtins` crate attribute.

## Risks

The risk is either allowing unwanted builtin insertion under `no_builtins` or failing to use normal GCC builtin optimization when the attribute is absent.

## Test and Build Signals

The signal is object inspection: `memset` must not be referenced for this file.
