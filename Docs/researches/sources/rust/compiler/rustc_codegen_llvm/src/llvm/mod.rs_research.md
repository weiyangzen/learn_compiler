# Research: sources/rust/compiler/rustc_codegen_llvm/src/llvm/mod.rs

## Purpose

`llvm/mod.rs` is the public crate-internal facade over raw LLVM FFI. It re-exports generated/bound types and provides small safer wrappers for attributes, globals, intrinsics, names, COMDATs, module flags, operand bundles, errors, strings, and common LLVM value/module operations.

## Important APIs and Data Structures

- Re-exports include `CallConv`, `CodeGenOptSize`, `conversions`, `ffi`, `metadata_kind`, and Enzyme FFI.
- Attribute helpers include `AddFunctionAttributes`, `AddCallSiteAttributes`, `CreateAttrStringValue`, `CreateAlignmentAttr`, `CreateRangeAttr`, and `AttributeKind::create_attr`.
- `AttributePlace` maps return, argument, and function attribute placement to LLVM's numeric convention.
- Global helpers include `add_global`, `set_initializer`, `set_linkage`, `get_visibility`, `set_comdat`, `SetUniqueComdat`, `set_section`, `set_thread_local_mode`, `set_dso_local`, and `add_alias`.
- `Intrinsic` wraps nonzero LLVM intrinsic IDs and exposes lookup, overload/target-specific checks, and declaration lookup.
- `OperandBundleBox` owns and disposes an LLVM operand bundle.

## Control Flow

Most functions are thin wrappers that enter `unsafe` and call one FFI symbol. A few add checks or conversions: `LLVMRustResult::into_result` maps success/failure to `Result`; `CreateRangeAttr` converts inclusive Rust wrapping ranges to LLVM's exclusive upper-bound representation; `get_param` asserts bounds before `LLVMGetParam`; `get_value_name` copies LLVM's name buffer before it can be invalidated; `last_error` copies and frees an LLVM-owned error string.

## Dependencies

The module depends on `libc`, `rustc_abi` layout primitives, `rustc_llvm::RustString`, `CString`/`CStr`, local `AsCCharPtr`, and the raw FFI modules. It also depends on LLVM ownership conventions for strings, attributes, operand bundles, and module globals.

## Integration Points

This facade is used by type lowering, mono item predefinition, builders, debug info, backend write, module metadata, intrinsic declaration, sanitizer attributes, and alias/codegen-unit handling. It is the preferred import path for backend code that needs LLVM objects without reaching directly into `ffi.rs`.

## Risks

Wrapper safety depends on correct lifetimes and ownership assumptions around LLVM contexts and modules. Range attributes must not exceed 128 bits because the wrapper passes two `u64` words per bound. COMDAT setup is target-sensitive. Attribute placement indices must match LLVM conventions exactly. Operand bundles must be disposed exactly once.

## Test and Build Signals

Useful signals include successful LLVM IR generation, verifier-clean modules, intrinsic lookup tests, attribute/codegen tests, COMDAT/linkonce tests, debug string rendering, and absence of crashes when invalid parameter indices are caught by Rust assertions rather than LLVM segfaults.
