# Research: sources/rust-clippy/tests/ui/from_raw_with_void_ptr.rs

## Purpose
This UI test exercises `clippy::from_raw_with_void_ptr`, `clippy::unnecessary_cast` coverage for from raw with void ptr scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::from_raw_with_void_ptr, clippy::unnecessary_cast
- Functions: main
- API families used: numeric casts/arithmetic, pointer/raw APIs

## Control Flow
- Entry/driver functions include main, which group positive and negative lint examples.
- Most examples are not intended to execute meaningfully; they compile to expose Clippy diagnostics and non-diagnostics.

## Dependencies
- Crate attributes: #![warn(clippy::from_raw_with_void_ptr)]; #![allow(clippy::unnecessary_cast)]
- Imports: std::ffi::c_void; std::rc::Rc; std::sync::Arc

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::from_raw_with_void_ptr, clippy::unnecessary_cast, allowing the harness to run the focused scenario without external setup.

## Risks
- Unsafe or raw-pointer cases are present; preserving type and ownership semantics matters more than cosmetic rewrites.

## Test/Build Signals
- Source size: 40 lines, 1259 bytes.
- Lint levels are declared with crate attributes, including #![warn(clippy::from_raw_with_void_ptr)]; #![allow(clippy::unnecessary_cast)].
- Inline comments mark expected behavior, including: must lint; shouldn't be linted.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
