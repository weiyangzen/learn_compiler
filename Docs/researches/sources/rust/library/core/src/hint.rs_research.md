# Research: sources/rust/library/core/src/hint.rs

## Purpose

`hint.rs` exposes compiler and processor hints used for optimization, benchmarking, branch prediction, prefetching, and unsafe invariant communication.

## Important APIs and Data Structures

- Unsafe hints: `unreachable_unchecked` and `assert_unchecked`.
- Runtime/CPU hints: `spin_loop`, `cold_path`, `likely`, `unlikely`, and `select_unpredictable`.
- Benchmarking/lint helper APIs: `black_box` and unstable `must_use`.
- Prefetch APIs: `Locality`, `prefetch_read`, `prefetch_read_non_temporal`, `prefetch_write`, `prefetch_write_non_temporal`, and `prefetch_read_instruction`.
- `Locality::to_llvm` maps cache locality levels to LLVM constants.

## Control Flow

Unsafe invariant hints call UB-check machinery in checked modes, then lower to compiler intrinsics. `spin_loop` selects a target-specific pause/yield instruction or a no-op. `select_unpredictable` stores both values in `MaybeUninit`, uses the intrinsic to choose pointers, drops the unselected value, and returns the selected value. Prefetch helpers dispatch to intrinsic variants based on `Locality`.

## Dependencies

The file depends on `crate::intrinsics`, `crate::ub_checks`, `crate::mem::MaybeUninit`, `crate::marker::Destruct`, architecture modules under `crate::arch`, and `cfg_select`.

## Integration Points

These APIs are used across core/std and user code for low-level optimization. Several functions are stable public `core::hint` APIs, while branch-likelihood and prefetch APIs are unstable compiler intrinsic wrappers.

## Risks

`unreachable_unchecked` and `assert_unchecked(false)` are immediate undefined behavior and can miscompile unrelated code. Hints may hurt performance or be ignored. `select_unpredictable` must handle panics while dropping the unselected value without leaking or double-dropping. Prefetch functions accept invalid pointers because they must not actually dereference them.

## Test and Build Signals

Signals include const-eval tests for const-stable hints, Miri UB-precondition tests, architecture build coverage for `spin_loop`, codegen tests for branch and select hints, panic/drop tests for `select_unpredictable`, and feature-gated tests for prefetch APIs.
