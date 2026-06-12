# Research: sources/rust/library/core/src/profiling.rs

## Purpose

This file defines compiler profiling marker functions for move and copy instrumentation. The functions are not intended to run; they are symbolic targets that the compiler can reference in synthetic debug information when `-Z annotate-moves` is enabled.

## Important APIs and Data Structures

- `compiler_move<T, const SIZE: usize>(_src: *const T, _dst: *mut T)` is unstable and marked `#[lang = "compiler_move"]`.
- `compiler_copy<T, const SIZE: usize>(_src: *const T, _dst: *mut T)` is unstable and marked `#[lang = "compiler_copy"]`.
- `SIZE` encodes `size_of::<T>()` for profiler convenience.
- Both functions take raw source and destination pointers and return `()`.

## Control Flow

Both functions immediately call `unreachable!` with explanatory messages. Under normal execution they are never called; the compiler uses them as marker identities in debug/profiling output rather than as real move/copy routines.

## Dependencies

The file depends on lang-item attributes, the unstable `profiling_marker_api` feature, raw pointer types, const generics, and the core `unreachable!` macro. It is tied to compiler support for `-Z annotate-moves`.

## Integration Points

The compiler recognizes the `compiler_move` and `compiler_copy` lang items and can emit synthetic debug info that makes generated memcpy-like move/copy operations appear as calls to these functions in profilers. Profiling tools and users can then distinguish moves from copies and inspect type size information.

## Risks

These functions must remain non-runtime markers. If instrumentation accidentally emitted real calls, execution would panic via `unreachable!`. Signature changes would break compiler expectations and profiler symbol interpretation. Because this is unstable, the API can evolve, but lang-item alignment with the compiler is mandatory.

## Test and Build Signals

Signals include `core` build success, lang-item resolution tests, feature-gate checks, compiler tests for `-Z annotate-moves`, and debug-info/profiler-output tests that confirm move and copy markers are emitted synthetically rather than called.
