# Research: sources/rust/src/tools/miri/src/shims/native_lib/mod.rs

## Purpose
This file implements Miri's optional ability to call functions from explicitly supplied native shared libraries. It converts interpreted values into libffi arguments, invokes host code, and reconciles return values and memory side effects back into Miri state.

## Important APIs/Data Structures
`OwnedArg` owns libffi type metadata plus raw bytes. `MemEvents`, `AccessEvent`, and `AccessRange` describe traced native memory accesses. Private helpers include `call_native_raw`, `get_func_ptr_explicitly_from_lib`, `tracing_apply_accesses`, `op_to_ffi_arg`, `ffi_ret_to_mem`, `adt_to_ffitype`, and `ty_to_ffitype`. `build_libffi_closure` creates callback stubs for Rust function pointers passed to native code. Public `call_native_fn` performs lookup, conversion, call, tracing application, and return storage.

## Control Flow
`call_native_fn` finds a symbol directly exported by configured libraries, checks whether tracing is active, converts each argument, exposes reachable allocations, marks mutable memory as potentially written when tracing is unavailable, performs the libffi call through `trace::Supervisor::do_ffi`, applies traced accesses if present, and stores the raw return bytes into the destination.

## Dependencies
The module depends on `libffi`, `libloading`, `serde`, rustc layout APIs, Miri allocation/provenance APIs, optional ptrace tracing, and platform `dladdr` behavior.

## Integration Points
The top-level foreign dispatcher calls this before built-in shims when native libraries are configured. The trace submodule supplies memory-access events. Function pointer closures communicate back to the active interpreter through `native_lib_ecx_interchange`.

## Risks
Only a restricted ABI/type subset is supported. Passing pointers to native code exposes provenance and can overapproximate writes without tracing. Symbol lookup rejects dependency-exported symbols by comparing `dladdr` paths, which is platform-sensitive. Native callbacks into Rust are currently unsupported and abort after diagnostics.

## Test/Build Signals
Signals include native-lib feature builds, simple scalar FFI calls, `repr(C)` struct arguments, pointer arguments, mutable memory writes with and without tracing, unsupported types, symbol lookup in dependencies, and callback diagnostics.
