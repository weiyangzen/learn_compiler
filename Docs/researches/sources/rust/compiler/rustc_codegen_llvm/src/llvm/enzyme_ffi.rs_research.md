# Research: sources/rust/compiler/rustc_codegen_llvm/src/llvm/enzyme_ffi.rs

## Purpose

This file exposes LLVM-wrapper and Enzyme FFI needed by Rust's experimental autodiff support. It declares raw C functions for manipulating LLVM IR objects, dynamically loads Enzyme symbols from the sysroot, provides an `EnzymeWrapper` singleton, and wraps Enzyme type-tree handles in a Rust `TypeTree` RAII type.

The file is intentionally FFI-heavy and keeps Enzyme-specific dynamic loading and type-tree operations isolated from the rest of codegen.

## Important APIs and Data Structures

- `CTypeTreeRef` is a raw pointer to an opaque `EnzymeTypeTree`.
- `EnzymeTypeTree` is an opaque zero-sized FFI marker.
- `CConcreteType` mirrors Enzyme concrete type tags such as integer, pointer, half, float, double, unknown, and FP128.
- `TypeTree` owns a `CTypeTreeRef` and frees it on drop.
- The `#[link(name = "llvm-wrapper", kind = "static")]` extern block declares LLVM wrapper helpers used by autodiff-oriented code, including metadata queries, instruction erasure, function verification, attribute checks/removal, function iteration, builder positioning, and call lookup.
- The second extern block declares direct LLVM helpers such as dumping modules/values, reading function calling convention/params, and finding named functions.
- `LLVMRustVerifierFailureAction` mirrors LLVM verifier failure actions.
- `Enzyme_AD::EnzymeWrapper` stores dynamically loaded Enzyme function pointers, command-line option variable pointers, `registerEnzymeAndPassPipeline`, and the loaded `libloading::Library`.
- `EnzymeLibraryError` distinguishes missing Enzyme libraries from load/symbol failures.

## Control Flow

`EnzymeWrapper::get_or_init` uses a process-global `OnceLock<Mutex<EnzymeWrapper>>`. The first call resolves the Enzyme shared-library path using the sysroot and LLVM major version, opens it with `libloading`, loads all required function and option symbols, and stores the wrapper in the mutex. Later calls return the existing locked wrapper.

`call_dynamic` performs the actual dynamic loading:

- `get_enzyme_path` scans sysroot candidate paths for `libEnzyme-<LLVM major>.<DLL extension>`.
- `load_ptrs_by_symbols_fn!` loads callable Enzyme functions.
- `load_ptrs_by_symbols_mut_void!` loads global option/pipeline symbols as raw mutable pointers.
- The wrapper is constructed only after all required symbols are present.

`TypeTree` methods acquire the initialized wrapper and forward operations to Enzyme:

- `new` and `from_type` allocate type trees.
- `clone` duplicates a tree.
- `merge` combines two trees and drops the consumed tree.
- `shift` adjusts indices using a data-layout string and offsets.
- `insert` inserts concrete type entries at an index path.
- `Display` obtains a C string from Enzyme, renders it, and frees the string.
- `Drop` frees the underlying Enzyme tree.

## Dependencies

This file depends on:

- `libc` C types and `libloading` for dynamic shared-library access.
- `rustc_session::config::Sysroot`, `host_tuple`, and `rustc_session::filesearch` for locating the Enzyme library in the active toolchain/sysroot.
- `rustc_middle::bug` for internal error reporting in wrapper configuration paths.
- Local LLVM FFI types: `AttributeKind`, `BasicBlock`, `Context`, `Metadata`, `Module`, `Type`, `Value`, `Bool`, `Builder`, `MetadataKindId`, and `LLVMRustVersionMajor`.

## Integration Points

- `lib.rs` initializes `EnzymeWrapper` early when `-Zautodiff=Enable` is active.
- Autodiff builder code can use `TypeTree` and the raw wrapper helpers to construct Enzyme type information and manipulate generated LLVM IR.
- LTO/autodiff pipeline setup uses `registerEnzymeAndPassPipeline` and mutable option variables exposed through `EnzymeWrapper` setters.
- FFI functions for instruction removal, metadata, verification, attributes, and function traversal are available to downstream autodiff code that needs to patch or inspect LLVM IR around Enzyme.

## Risks

- The wrapper requires exact Enzyme symbol names. A library version mismatch or changed symbol name becomes a load failure.
- `get_enzyme_path` is tied to sysroot layout, host tuple, LLVM major version, and platform DLL extension.
- The global `Mutex` serializes wrapper access but also means setters mutate process-global Enzyme options. Interleaved compiler work must treat these options carefully.
- `unsafe impl Send` and `Sync` for `EnzymeWrapper` rely on the assumption that the loaded library and raw option pointers are safe under the mutex-mediated access pattern.
- `TypeTree::drop` calls `EnzymeWrapper::get_instance`, which panics if a `TypeTree` exists after wrapper initialization has somehow not occurred. Normal construction also requires initialization.
- `Display` trusts Enzyme's returned C string pointer and frees it using the paired Enzyme function. A mismatch here would be memory-unsafe.
- The many raw LLVM helper functions expose mutation and erasure of IR; callers must preserve LLVM dominance, builder position, attributes, and verifier invariants.

## Test and Build Signals

- Build tests should ensure the FFI declarations match the static `llvm-wrapper` and that all Rust call sites compile.
- Runtime autodiff tests should cover both successful Enzyme loading and diagnostic paths for missing/unloadable Enzyme libraries.
- Type-tree tests should exercise allocation, cloning, merging, shifting, insertion, display conversion, and drop behavior under `-Zautodiff`.
- IR-manipulation helpers should be verified indirectly through Enzyme/autodiff codegen tests plus LLVM verifier checks.
- This research pass did not run autodiff tests or load Enzyme; it inspected only the listed source file.
