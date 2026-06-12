# Research: sources/rust/library/coretests/tests/clone.rs

## Purpose

Tests clone behavior for references, `clone_from`, cloning into uninitialized memory, panic drop cleanup, strings, C strings, metadata, and const clone.

## Important APIs and Data Structures

Important APIs are `CloneToUninit`, `CStr`, `MaybeUninit`, `ptr`, `clone`, `clone_from`, `clone_to_uninit`, and C string metadata checks.

## Control Flow

Tests validate double-reference clone behavior, clone-from replacement, successful slice cloning into uninit storage, panic cleanup under unwind, string and CStr cloning, CStr metadata length including NUL, and const clone evaluation.

## Dependencies

Depends on `core::clone::CloneToUninit`, `core::ffi::CStr`, `core::mem::MaybeUninit`, and `core::ptr`.

## Integration Points

Part of coretests for clone semantics and unsafe uninitialized clone support.

## Risks

Panic cleanup coverage is gated to unwind builds. Uninit-memory tests require careful pointer handling to avoid reading uninitialized values.

## Test and Build Signals

Test signal is passing clone behavior tests and unwind-only panic cleanup test when enabled.
