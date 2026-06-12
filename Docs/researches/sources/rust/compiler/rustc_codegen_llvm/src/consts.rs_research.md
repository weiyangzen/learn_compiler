# Research: sources/rust/compiler/rustc_codegen_llvm/src/consts.rs

## Purpose

`consts.rs` lowers Rust constants and statics into LLVM constants and global variables. It converts interpreter `Allocation` objects into LLVM aggregate constants, declares or defines statics with correct linkage, visibility, TLS, sections, sanitizer metadata, Objective-C references, and used lists, and implements the `StaticCodegenMethods` trait for the LLVM backend.

The file is responsible for preserving Rust and target-level static semantics while presenting LLVM with globals it can optimize and link correctly.

## Important APIs and Data Structures

- `const_alloc_to_llvm` converts an interpreter allocation into an LLVM constant.
- `codegen_static_initializer` evaluates a static initializer and converts it.
- `check_and_apply_linkage` handles imported statics and `extern_weak` special cases.
- `CodegenCx::static_addr_of_mut` and `static_addr_of_impl` create private mutable/constant globals.
- `CodegenCx::get_static` and `get_static_inner` resolve static declarations.
- `codegen_static_item` defines a static and applies all attributes.
- `add_used_global` and `add_compiler_used_global` populate `llvm.used` and `llvm.compiler.used` lists.
- Objective-C helpers emit class-name, class-ref, selector-ref, and module-info globals.
- `StaticCodegenMethods` connects this logic to generic codegen.

## Control Flow

`const_alloc_to_llvm` walks an allocation from offset zero, alternating raw initialized/uninitialized byte chunks and pointer relocations. It emits undef chunks only when the number of chunks is below the configured threshold; otherwise it emits raw bytes to avoid huge constants. Pointer relocations are read with target endianness and lowered through `scalar_to_backend`. A single chunk is returned directly, otherwise chunks are packed into a struct.

`get_static` determines the LLVM type for a static, using a dummy type for nested statics, then calls `get_static_inner`. `get_static_inner` checks the instance cache, asserts local CGU statics should already be cached, declares local statics or external/imported statics, applies hidden visibility, TLS, DLL import storage, DSO-local assumptions, and caches the value.

`codegen_static_item` evaluates and converts the initializer, obtains the global, and may replace the declared global with a new one if the initializer LLVM type differs from the declared type. It records RAUW work for later, applies alignment, initializer, constantness, debug info, TLS, wasm custom-section metadata or link sections, sanitizer attrs, and `used` lists.

## Dependencies

The file depends on interpreter allocation APIs, Rust ABI/layout traits, HIR codegen attributes, `MonoItem`, target architecture data, local `base`, `debuginfo`, `common`, and LLVM wrappers.

## Integration Points

`common.rs` calls `const_alloc_to_llvm` while lowering scalar pointers. `builder.rs` uses `get_static` through `StaticBuilderMethods`. `context.rs` stores caches and RAUW lists used here. Backend finalization must consume `used_statics`, `compiler_used_statics`, and `statics_to_rauw`.

## Risks

Static lowering is sensitive to target data layout, pointer provenance, and relocations. Type mismatch recovery through creating a replacement global requires later RAUW to be correct. Linkage/visibility/DLL import decisions affect linkability across crates and platforms. Wasm custom sections reject provenance-bearing allocations. Overly large partially-uninit constants can cause compile-time blowups if threshold behavior regresses.

## Test/Build Signals

Coverage should include statics with relocations, mutable and immutable allocations, ZST constants, uninitialized padding, custom link sections, wasm custom sections, TLS, `#[used]`, `extern_weak`, Objective-C class/selector references, and Windows DLL import cases. LLVM verifier, linker tests, and IR snapshots for linkage/section/alignment metadata are important.
