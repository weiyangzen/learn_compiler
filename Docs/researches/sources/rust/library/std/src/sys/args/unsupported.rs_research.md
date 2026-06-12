# Research: sources/rust/library/std/src/sys/args/unsupported.rs

## Purpose
Provides an empty command-line argument iterator for targets without args support.

## Important APIs/Data Structures
Defines empty `Args`, `args()`, `Debug`, `Iterator`, `DoubleEndedIterator`, and `ExactSizeIterator`.

## Control Flow
`args()` constructs `Args {}`. All iteration methods return no items, `size_hint` is `(0, Some(0))`, and `len` is zero.

## Dependencies
Depends only on `OsString`, `fmt`, and iterator traits.

## Integration Points
Used by `args/mod.rs` fallback branch for unsupported targets.

## Risks
Callers get a valid but always-empty iterator, which may hide missing platform support if a target should have arguments.

## Test/Build Signals
Build signal is falling through to the unsupported cfg branch. Tests should assert empty iterator behavior and debug list formatting.
