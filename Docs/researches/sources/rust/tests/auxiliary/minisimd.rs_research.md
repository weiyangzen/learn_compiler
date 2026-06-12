# Research: sources/rust/tests/auxiliary/minisimd.rs

## Purpose

`sources/rust/tests/auxiliary/minisimd.rs` is a auxiliary support source used by compiler tests. Auxiliary crate for tests that need SIMD types. Historically the tests just made their own, but projections into simd types was banned by <https://github.com/rust-lang/compiler-team/issues/838>, which breaks `derive(Clone)`, so this exists to give easily-usable types that can be used without copy-pasting the definitions of the helpers everywhere. This makes no attempt to guard against ICEs. Using it with proper types and such is your responsibility in the tests you write. nightly features. Remove this when.

## Important APIs/Data Structures

Functions/entry points: `clone`, `fmt`, `from_array`, `as_array`, `into_array`, `splat`, `eq`, `index`. Types/data structures: `struct Simd`, `struct PackedSimd`, `type u8x2`, `type u8x4`, `type u8x8`, `type u8x16`, `type u8x32`, `type u8x64`, `type u16x2`, `type u16x4`, `type u16x8`, `type u16x16`, `type u16x32`, `type u32x2`, `type u32x4`, `type u32x8`, `type u32x16`, `type u64x2`, and 38 more. Constants/statics: `N`, `fn`, `Self`. Imports/includes: `assert_eq`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `clone`, `fmt`, `from_array`, `as_array`, `into_array`, `splat`, `eq`, `index`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `assert_eq`; the auxiliary `minisimd` SIMD shim.

## Integration Points

It integrates with the Rust compiletest suite as a support-library compilation case. The symbols `clone`, `fmt`, `from_array`, `as_array`, `into_array`, `splat` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

No explicit compiletest directives are embedded in the file; it relies on the surrounding test suite defaults. The file carries 2 FileCheck-style expectation lines; prefixes `FIXME`. Expected signal is successful compilation as an auxiliary crate/object and correct behavior when linked into dependent tests.
