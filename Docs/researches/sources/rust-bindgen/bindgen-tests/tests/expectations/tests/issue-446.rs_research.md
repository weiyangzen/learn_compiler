# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-446.rs

## Purpose
checks default generation for small C++ placeholder structs.

## Important APIs/Data Structures
structs `List` and `PersistentRooted`, each with byte placeholder fields and zeroing `Default`.

## Control Flow
only `Default` has runtime behavior, filling the struct storage with zero bytes.

## Dependencies
depends on `std::mem::MaybeUninit` and `std::ptr::write_bytes`.

## Integration Points
serves expectation coverage for generated placeholders used by larger SpiderMonkey-style APIs.

## Risks
risk is invalid default semantics or ABI placeholder drift.

## Test/Build Signals
layout assertions and successful derive/default compilation are the build signals.
