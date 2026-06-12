# Research: sources/rust/library/unwind/src/unwinding.rs

## Purpose
This file provides a libunwind-compatible shim backed by the Rust `unwinding` crate's ABI implementation. It adapts public `_Unwind_*` names and C-compatible types to `unwinding::abi` data structures.

## Important APIs/Data Structures
It defines `_Unwind_Action` flags, `_Unwind_Reason_Code`, `_Unwind_Exception_Class`, `_Unwind_Word`, `_Unwind_Ptr`, `_Unwind_Exception_Cleanup_Fn`, `_Unwind_Context`, and `_Unwind_Exception`. It reexports `UnwindContext`, `UnwindException`, and custom EH-frame finder types such as `EhFrameFinder`, `FrameInfo`, `FrameInfoKind`, and `set_custom_eh_frame_finder`. The `unwinder_private_data_size` is computed from `UnwindException` size minus the public exception header fields.

## Control Flow
Each exported unsafe function casts incoming `_Unwind_Context` or `_Unwind_Exception` pointers to the `unwinding::abi` equivalents, delegates to the `unwinding` crate, and converts returned pointers or reason codes back to the C ABI surface. `_Unwind_RaiseException` transmutes the internal reason code representation into the local `_Unwind_Reason_Code`.

## Dependencies
The file depends on `core::ffi::{c_int, c_void}` and the external crate/module path `unwinding::abi` plus `unwinding::custom_eh_frame_finder`. It assumes ABI layout compatibility between `_Unwind_Exception` and `UnwindException`.

## Integration Points
It integrates Rust's unwind crate implementation with code expecting libunwind's `_Unwind_*` API. The custom EH-frame finder hooks allow embedding or runtime environments to supply frame metadata to unwinding.

## Risks
All pointer casts are unsafe and rely on exact layout compatibility. The computed private data size must stay aligned with the `unwinding` crate's `UnwindException`. The `_Unwind_GetIPInfo` implementation dereferences a pointer after converting an integer-like return to `_Unwind_Word`, so incorrect assumptions about the underlying API can become undefined behavior.

## Test/Build Signals
Useful signals are builds that select this backend, tests that raise/delete exceptions, and tests that exercise custom EH-frame discovery. ABI layout checks, if present elsewhere, are especially valuable because the file does not contain local tests.
