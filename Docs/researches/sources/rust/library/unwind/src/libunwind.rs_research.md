# Research: sources/rust/library/unwind/src/libunwind.rs

## Purpose
This file exposes Rust-facing FFI declarations and ABI-compatible data types for the platform libunwind implementation. It is the native unwinder backend for most non-wasm targets, including DWARF, SjLj, ARM EHABI, Windows GNU, and Cygwin cases.

## Important APIs/Data Structures
`_Unwind_Reason_Code`, `_Unwind_Exception_Class`, `_Unwind_Word`, `_Unwind_Ptr`, `_Unwind_Exception`, and opaque `_Unwind_Context` mirror the C unwinder ABI. The `unwinder_private_data_size` constant is selected per architecture/OS so `_Unwind_Exception` has the layout expected by the target unwinder. The file declares core APIs such as `_Unwind_Resume`, `_Unwind_DeleteException`, `_Unwind_GetLanguageSpecificData`, `_Unwind_GetRegionStart`, `_Unwind_GetTextRelBase`, `_Unwind_GetDataRelBase`, `_Unwind_RaiseException`, and `_Unwind_Backtrace`.

## Control Flow
The top-level definitions establish target-independent reason codes and exception layout, then `cfg_select!` branches into non-ARM-EHABI and ARM-EHABI register access APIs. On ARM EHABI, `_Unwind_GetGR`, `_Unwind_SetGR`, `_Unwind_GetIP`, `_Unwind_SetIP`, `_Unwind_GetIPInfo`, and `_Unwind_FindEnclosingFunction` are implemented as Rust wrappers around VRS calls or no-op behavior. A later `cfg_select!` chooses SjLj raise support for 32-bit Apple ARM except watchOS, or the normal `_Unwind_RaiseException`/`_Unwind_Backtrace` declarations elsewhere.

## Dependencies
The file depends on `core::ffi::{c_int, c_void}`, `cfg_select!`, target `cfg` values, and external C/libunwind symbols. The `llvm-libunwind` feature can add `#[link(name = "unwind", kind = "static", modifiers = "-bundle")]` on selected OSes. WASI adds a direct `#[link(name = "unwind")]`.

## Integration Points
The exported names are consumed by Rust panic/unwind runtime code and personality routines that need the platform unwinder ABI. The exception layout must match the runtime unwinder. Windows GNU/Cygwin integration includes `_GCC_specific_handler` and opaque SEH-related types for exception dispatch.

## Risks
The largest risk is ABI drift: an incorrect `unwinder_private_data_size`, calling convention, link modifier, or ARM register convention can cause memory corruption or failed unwinds. ARM EHABI pointer/thumb-bit handling is subtle. Link attributes intentionally also affect symbol reexport behavior, so changing them can affect dynamic `std` builds.

## Test/Build Signals
Build coverage is mainly target-matrix based: successful `std`/`panic_unwind` builds and unwind tests on supported targets validate symbol availability and layout. Important signals include `llvm-libunwind` builds on Linux/Fuchsia/Xous, WASI `-Zbuild-std`, ARM EHABI exception tests, Apple 32-bit ARM SjLj paths, and Windows GNU/Cygwin exception handling.
