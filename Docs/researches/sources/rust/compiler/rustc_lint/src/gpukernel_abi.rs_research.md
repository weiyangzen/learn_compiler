# Research: sources/rust/compiler/rustc_lint/src/gpukernel_abi.rs

## Purpose

`gpukernel_abi.rs` checks functions using the `"gpu-kernel"` ABI. It warns about argument types that are unreliable for GPU kernel entry points and about kernels whose exported symbol name remains mangled.

## Important APIs/Data Structures

The file declares `IMPROPER_GPU_KERNEL_ARG` and `MISSING_GPU_KERNEL_EXPORT_NAME`, implemented by `ImproperGpuKernelLint`. `CheckGpuKernelTypes` is a `TypeFolder` that marks invalid types while recursively folding a type. It allows primitive scalars and thin raw pointers, but rejects ADTs, aliases, arrays, references, slices, trait objects, function types, tuples, and fat pointers with metadata.

## Control Flow

`check_fn` filters to item functions and methods with `ExternAbi::GpuKernel`. It resolves and erases the function signature, then zips signature input types with HIR input nodes. Each input type is folded by `CheckGpuKernelTypes`; if invalid types were found, the pass emits `IMPROPER_GPU_KERNEL_ARG` on the corresponding parameter. Finally, it checks whether the function has `NoMangle` or `ExportName`; if not, it emits `MISSING_GPU_KERNEL_EXPORT_NAME` over the function span.

## Dependencies

The pass depends on ABI metadata from `rustc_abi::ExternAbi`, HIR function kinds and declarations, type folding APIs from `rustc_middle::ty`, `Ty::pointee_metadata_ty_or_projection`, and HIR attribute lookup through `find_attr!`.

## Integration Points

This lint integrates with rustc's ABI checking for GPU kernels, codegen symbol naming expectations, and typed diagnostics `ImproperGpuKernelArg` and `MissingGpuKernelExportName`. It uses late-lint type information to inspect the actual normalized signature rather than only surface syntax.

## Risks

The accepted type set is intentionally narrow. If GPU ABI support evolves, the type folder may need updates to avoid rejecting newly supported kernel parameter types. Fat-pointer detection depends on metadata being unit for thin pointers.

## Test/Build Signals

Tests should cover primitive arguments, raw thin pointers, slices or trait-object raw pointers, arrays, structs, references, methods versus free functions, mangled kernel names, and kernels annotated with `no_mangle` or `export_name`.
