# Research: sources/rust/compiler/rustc_llvm/src/lib.rs

## Purpose

`rustc_llvm/src/lib.rs` provides Rust-side support code for the C++ LLVM wrapper crate. It defines the opaque `RustString` ABI used by C++ to append bytes into Rust-owned buffers and initializes whichever LLVM targets were enabled by the crate build script.

## Important APIs and Data Structures

- Opaque extern type `RustString` is used in FFI signatures as an unsized handle.
- `RustString::build_byte_buffer` creates a temporary `RustStringInner`, passes it to a closure as `&RustString`, and returns the collected bytes.
- `RustStringInner` owns `RefCell<Vec<u8>>` and provides `as_opaque`, `from_opaque`, and `into_inner`.
- `LLVMRustStringWriteImpl` is the exported C ABI function that C++ `RawRustStringOstream` links against.
- `initialize_available_targets` uses an `init_target!` macro and `cfg(llvm_component = "...")` gates to call LLVM target initializers.

## Control Flow

For C++ string output, Rust allocates a `RustStringInner`, casts its reference to the opaque extern type, lets C++ call back into `LLVMRustStringWriteImpl` one or more times, then consumes the inner buffer. The write function rebuilds a Rust slice from the raw pointer and length, then appends it to the `Vec<u8>`.

Target initialization expands one block per supported LLVM target component. If the component was enabled by build configuration, the block declares the needed LLVM initialization symbols and calls them unsafely; otherwise it compiles to an empty `init` function.

## Dependencies

The file depends on unstable `extern_types`, `libc::size_t`, `RefCell`, pointer casts, raw slices, and build-script-provided `cfg(llvm_component = "...")` values. It links to LLVM target initializer symbols supplied by the native LLVM build.

## Integration Points

C++ wrappers use `RustStringRef` and `RawRustStringOstream` to write diagnostics, pass timings, mangled names, printed IR fragments, and cache keys into buffers allocated by Rust. `initialize_available_targets` is called before target-machine creation so LLVM knows about enabled backends.

## Risks

The opaque cast is only sound for `RustString` values created by `RustStringInner::as_opaque`; arbitrary references would make `from_opaque` invalid. `LLVMRustStringWriteImpl` trusts the C++ pointer and length. `RefCell` catches reentrant mutable borrows at runtime, not compile time. Missing or mismatched `llvm_component` cfg values lead to uninitialized targets or unresolved initializer symbols.

## Test and Build Signals

Signals include successful linking of `LLVMRustStringWriteImpl`, C++ wrappers returning expected byte buffers, target initialization for the configured LLVM component set, and codegen tests for all enabled architectures. Unsoundness typically appears as crashes in C++ string-output paths or target lookup failures during backend initialization.
