# Research: sources/rust/library/std/src/sys/pal/windows/compat.rs

## Purpose

This file provides the Windows compatibility layer for APIs that may not exist on every supported Windows release. It implements delayed DLL symbol binding so std can call newer APIs when available while using fallback behavior or optional preloading on older targets such as `target_vendor = "win7"`.

## Important APIs/Data Structures

Key pieces are the `ansi_str!`, `compat_fn_with_fallback!`, and `compat_fn_optional!` macros, `const_cstr_from_bytes`, `Module`, and `load_synch_functions`. `Module` wraps a non-null DLL handle and exposes `new` and `proc_address` for loaded-module lookup.

## Control Flow

On win7, a `.CRT$XCT` static initializer calls `init`, which preloads selected synchronization functions. Generated compatibility modules start with an atomic function pointer targeting a loader shim. The first call resolves the symbol with `GetModuleHandleA` and `GetProcAddress`, stores either the real function pointer or a fallback, then tail-calls the selected implementation.

## Dependencies

The file depends on Windows C bindings in `crate::sys::c`, `CStr`, `c_void`, atomics generated inside macros, and linker/CRT initialization behavior on MSVC-style Windows targets.

## Integration Points

It is imported by `pal/windows/mod.rs` with `#[macro_use]` and used by Windows C binding modules to define functions whose availability differs across OS versions. `load_synch_functions` fills optional `WaitOnAddress` and `WakeByAddressSingle` pointers consumed by futex support.

## Risks

The code runs partly during CRT initialization, so allocation, loader recursion, and global-state access are deliberately avoided. Function signatures must exactly match the OS ABI. Relaxed atomic publication is cheap but assumes function pointer values are independently valid and immutable once selected.

## Test/Build Signals

Build signals are successful Windows target compilation, especially win7 configuration. Runtime signals are correct fallback behavior on old Windows and resolved fast paths on newer Windows. CI should exercise synchronization APIs, static initializer linkage, and missing-symbol cases where possible.
