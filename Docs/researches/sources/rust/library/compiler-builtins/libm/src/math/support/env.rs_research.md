# Research: sources/rust/library/compiler-builtins/libm/src/math/support/env.rs

## Purpose
This module models IEEE 754 rounding modes and exception status flags in pure Rust. It compensates for Rust's lack of direct floating-point environment support by passing rounding as data and returning status flags alongside values.

## Important APIs/Data Structures
`FpResult<T>` pairs a computed value with `Status`. `Round` encodes nearest-even, toward negative, toward positive, and toward zero. `Status(u8)` exposes flag constants for `OK`, `INVALID`, `DIVIDE_BY_ZERO`, `OVERFLOW`, `UNDERFLOW`, and `INEXACT`, plus flag queries and mutators.

## Control Flow
The logic is intentionally small: `FpResult::new` and `ok` construct results, `Status` methods test and modify bit masks, and `Status::with` combines flags. A test/internal `Debug` implementation formats active flags by walking each bit position.

## Dependencies
The module uses only `core::fmt` under `cfg(any(test, feature = "unstable-public-internals"))`. It is re-exported by `support/mod.rs` and consumed by parsers and generic math status routines.

## Integration Points
`hex_float` uses `Round` and `Status` for exact parsing and diagnostic errors. Generic float routines can return `FpResult` to keep status information testable without hardware exception side effects.

## Risks
These flags do not raise real hardware exceptions, so callers must not assume C `fenv` side effects. If hardware status-register integration is ever added, the bit layout may need platform-specific mapping.

## Test/Build Signals
The main build signal is downstream use in status-aware tests such as truncation and hex parsing. The custom `Debug` output is available in tests and unstable internals.
