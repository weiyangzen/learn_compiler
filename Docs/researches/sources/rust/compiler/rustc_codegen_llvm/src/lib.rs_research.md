# Research: sources/rust/compiler/rustc_codegen_llvm/src/lib.rs

## Purpose

This file is the crate root and backend entrypoint for the LLVM codegen backend. It declares the backend modules, exposes `LlvmCodegenBackend`, implements the `CodegenBackend`, `ExtraBackendMethods`, and `WriteBackendMethods` traits, and defines `ModuleLlvm`, the wrapper that owns an LLVM context/module pair plus its target machine.

It is the integration layer between the rustc driver/codegen framework and the backend-specific LLVM modules under `rustc_codegen_llvm`.

## Important APIs and Data Structures

- `LlvmCodegenBackend(())` is the concrete backend object returned as `Box<dyn CodegenBackend>`.
- `TimeTraceProfiler` initializes and finalizes LLVM's thread-local time trace profiler through `LLVMRustTimeTraceProfilerInitialize` and `LLVMRustTimeTraceProfilerFinishThread`.
- `ExtraBackendMethods` implementation:
  - `codegen_allocator` creates a metadata-like LLVM module and emits allocator methods.
  - `compile_codegen_unit` delegates actual CGU compilation to `base::compile_codegen_unit`.
- `WriteBackendMethods` implementation defines the backend's associated module, module buffer, target machine, and ThinLTO data types, then delegates optimization, LTO, codegen, serialization, and target machine creation to `back::*` modules.
- `CodegenBackend` implementation provides backend identity, initialization, provider hooks, printing support, feature queries, crate codegen, join, statistics, and final link.
- `ModuleLlvm` owns:
  - `llcx: &'static mut llvm::Context`
  - `llmod_raw: *const llvm::Module`
  - `tm: ManuallyDrop<OwnedTargetMachine>`

## Control Flow

Backend setup starts through `LlvmCodegenBackend::new`, then `CodegenBackend::init` initializes LLVM via `llvm_util::init`. If `-Zautodiff=Enable` is present, it attempts to initialize the Enzyme dynamic wrapper from the sysroot and emits fatal diagnostics for missing or unloadable components before enabling autodiff settings.

During compilation:

- `codegen_crate` calls the generic SSA crate-codegen driver with this backend type.
- `compile_codegen_unit` delegates individual codegen-unit lowering to `base`.
- `WriteBackendMethods` methods drive the post-MIR backend pipeline:
  - build target machines,
  - run Fat LTO or Thin LTO,
  - optimize modules,
  - emit object/codegen artifacts,
  - serialize modules for LTO.
- `join_codegen` downcasts the generic `OngoingCodegen` to the LLVM backend instance, waits for codegen completion, and writes LLVM timing JSON when requested.
- `link` delegates final artifact linking to `rustc_codegen_ssa::back::link::link_binary` with the LLVM archive builder.

`ModuleLlvm::new`, `new_metadata`, and `parse` create LLVM contexts, configure value-name discarding, create or parse modules, and attach either a full target machine or informational target machine. `Drop` explicitly drops the target machine before disposing the LLVM context to avoid use-after-free.

## Dependencies

This file depends on:

- `rustc_codegen_ssa` backend traits and pipeline data types.
- `rustc_middle`, `rustc_session`, `rustc_errors`, `rustc_metadata`, and `rustc_target` for compiler context, options, diagnostics, metadata, and target settings.
- Local backend modules:
  - `back::write`, `back::lto`, `back::archive`, and `back::owned_target_machine`.
  - `allocator`, `base`, `context`, `llvm`, and `llvm_util`.
  - All major codegen submodules are declared here: ABI, assembly, attributes, builder, coverage, debuginfo, intrinsics, types, values, and related helpers.
- Enzyme initialization is reached through `llvm::EnzymeWrapper` and `back::lto::enable_autodiff_settings`.

## Integration Points

- This file is the public backend object consumed by the rustc driver when selecting the LLVM backend.
- `provide` registers the `global_backend_features` query provider.
- `print` handles backend-specific `--print` requests for relocation models, code models, TLS models, stack protector strategies, and delegates the rest to `llvm_util`.
- `replaced_intrinsics` tells generic codegen which intrinsics are directly implemented in this backend and should not fall back to Rust bodies.
- `ModuleLlvm` is the module handle used by LTO, codegen, allocator generation, and module parsing.
- Link integration flows through `LlvmArchiveBuilderBuilder` and `link_binary`.

## Risks

- `ModuleLlvm` lifecycle is FFI-sensitive. The target machine must be dropped before the LLVM context or backend-owned LLVM resources can use freed memory.
- The downcast in `join_codegen` assumes the generic codegen result really belongs to `LlvmCodegenBackend`; a mismatch is a hard panic.
- Autodiff initialization happens early and is tied to sysroot layout plus the LLVM major version. Missing Enzyme libraries are fatal when autodiff is enabled.
- The backend trait methods mostly delegate to other modules, so changes here can accidentally bypass profiling, diagnostics, or module configuration expected by the broader rustc codegen pipeline.
- `replaced_intrinsics` must remain synchronized with actual implementations in `intrinsic.rs`, especially across LLVM version gates.

## Test and Build Signals

- A successful compiler build of `rustc_codegen_llvm` is the primary signal because this file wires trait contracts across many rustc crates.
- Driver-level tests should exercise backend selection, `--print` requests, LTO paths, target machine creation, allocator emission, and final linking.
- Autodiff initialization needs tests or manual checks with `-Zautodiff=Enable` and both present and missing Enzyme libraries.
- Timing/statistics options should be smoke-tested because they cross raw LLVM FFI and output-file handling.
- This research pass did not run a build or test suite; it inspected only the listed source file.
