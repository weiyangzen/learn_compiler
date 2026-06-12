# Research: sources/meson/test cases/failing build/13 rust werror/test.rs

## Purpose
- This file supplies Rust fixture code for Meson test case `13 rust werror` in the `failing build` test suite. It is one part of a focused fixture whose path name describes the behavior under test.
- File size signal: 5 lines, 84 bytes, content hash `57d136231c`. Representative lines: `fn main() {` | `println!("Hello, world {}!", 1 / 0);` | `}`.

## Important APIs/Data Structures
- Rust symbols include `main`.

## Control Flow
- Compiled as Rust fixture code; any `main` or exported function return behavior feeds the Meson build/link check.

## Dependencies
- Rust dependencies are limited to visible `use` items and crate defaults in this file.

## Integration Points
- Integrated by adjacent Meson targets that exercise Rust source handling or link-language diagnostics.

## Risks
- This is intentionally negative coverage; success often means Meson rejects or the test program exits nonzero.
- Compiler warning behavior may vary by toolchain, so warnings-as-errors tests need stable diagnostics.

## Test/Build Signals
- Compiler acceptance or rejection is the primary signal.
