# Research: sources/rust/compiler/rustc_codegen_llvm/src/back/owned_target_machine.rs

## Purpose

`owned_target_machine.rs` provides an RAII wrapper around LLVM's `TargetMachine`. It centralizes creation, non-null validation, raw access, and disposal of target machines returned by Rust's LLVM FFI.

## Important APIs and Data Structures

- `OwnedTargetMachine` is a `#[repr(transparent)]` wrapper containing `NonNull<llvm::TargetMachine>` and `PhantomData`.
- `OwnedTargetMachine::new` forwards target triple, CPU, features, ABI, code model, relocation model, optimization level, section options, debug info options, TLS/wasm settings, and data thresholds to `LLVMRustCreateTargetMachine`.
- `OwnedTargetMachine::raw` returns `&llvm::TargetMachine` for FFI calls that need the underlying LLVM object.
- The `Drop` implementation calls `LLVMDisposeTargetMachine`.

## Control Flow

Creation calls the LLVM FFI with copied C-string data and backend options. A null return is converted into `LlvmError::CreateTargetMachine` containing the target triple. A non-null pointer is wrapped in `OwnedTargetMachine`. Later, consumers call `raw` to pass the target machine to optimization, codegen, and LTO routines. When the wrapper is dropped, the LLVM target machine is disposed exactly once.

## Dependencies

The file depends on `crate::llvm` for the opaque target-machine type and creation/disposal functions, `LlvmError` for creation failures, C string types, `SmallCStr`, `NonNull`, and `PhantomData`.

## Integration Points

`back/write.rs` creates `OwnedTargetMachine` instances via `target_machine_factory`, `create_target_machine`, and `create_informational_target_machine`. `ModuleLlvm` and codegen/LTO paths use the wrapper to access the raw target machine during LLVM optimization, object emission, ThinLTO preparation, and offload bundling.

## Risks

The wrapper assumes `LLVMRustCreateTargetMachine` returns an owned pointer that must be released by `LLVMDisposeTargetMachine`. Any mismatch in ownership semantics would cause leaks or invalid frees. The type is intentionally not cloneable; adding cloning without LLVM support would risk double-free. Callers must not retain raw references beyond the wrapper lifetime.

## Test and Build Signals

Signals include successful target-machine creation across supported targets, fatal diagnostics for invalid target triples/configuration, no leaks or double-frees under sanitizer builds, and successful object/assembly emission paths that use the raw target machine. Option coverage should include split DWARF, debug compression, emulated TLS, wasm EH, relocation/code models, and section flags.
