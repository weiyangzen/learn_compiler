# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/mem/mod.rs

## Purpose
Exposes C memory intrinsic symbols and delegates their bodies to the selected memory implementation module.

## Important APIs/Data Structures
Conditionally selects `impls` from `x86_64.rs` when `feature = "arch"` and target is x86_64, otherwise from `impls.rs`. Public symbols include `memcpy`, `memmove`, `memset`, `memcmp`, `bcmp`, and `strlen`.

## Control Flow
`memcpy` calls `copy_forward`. `memmove` chooses forward or backward copy based on relative source/destination addresses. `memset`, `memcmp`, `bcmp`, and `strlen` forward to implementation helpers.

## Dependencies
Depends on `intrinsics!`, unsafe raw pointer APIs, `core::ffi`, and the selected `impls` module.

## Integration Points
Provides standard C memory symbols required by generated code and runtime libraries, with optional architecture-specific acceleration.

## Risks
`memmove` overlap direction must be correct. Symbol naming and unmangled export behavior are platform-sensitive. The functions must avoid accidentally invoking themselves through compiler-generated calls.

## Test/Build Signals
Tests should cover memcpy/memmove overlap, memset values/counts, memcmp/bcmp result semantics, strlen, and x86_64 arch-vs-portable implementation selection.
