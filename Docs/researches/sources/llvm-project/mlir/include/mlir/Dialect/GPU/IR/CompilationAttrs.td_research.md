# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/IR/CompilationAttrs.td

## Purpose
Defines GPU compilation-related attributes used to represent compiled kernel metadata, tables of kernels, serialized GPU objects, and offloading selection policy in the GPU dialect.

## Important APIs/data structures
The file defines `GPU_KernelMetadataAttr`, `GPU_KernelTableAttr`, `GPU_ObjectAttr`, `GPUObjectArrayAttr`, and `GPU_SelectObjectAttr`. `CompilationTarget` encodes object formats: offload, assembly, binary, and fatbin. `KernelMetadataAttr` stores kernel name, function type, optional argument attributes, and metadata; `KernelTableAttr` stores sorted/searchable kernel metadata; `ObjectAttr` binds a target attribute, object string, properties, and kernels.

## Control flow
This is TableGen declarative control flow: parameters, builders, assembly formats, and verifier declarations generate C++ attr classes. Runtime lookup and comparison behavior is declared through extra class declarations such as `lookup`, `getAttr`, `getArgAttr`, and `appendMetadata`.

## Dependencies
Includes `GPUBase.td` and `CompilationAttrInterfaces.td`. The target attribute is required to implement or promise `TargetAttrInterface`; offloading handlers use `OffloadingTranslationAttrTrait`.

## Integration points
`gpu.module` target lists and `gpu.binary` object arrays consume these attributes. `gpu-module-to-binary` emits `GPU_ObjectAttr` values, and LLVM translation uses `GPU_SelectObjectAttr` or another offloading handler to embed/select objects.

## Risks
Kernel names in `KernelTableAttr` must be unique; incorrect sorting or duplicate metadata can break lookup. `arg_attrs` must obey `FunctionOpInterface` constraints. The object format aliases need to stay aligned with downstream target serializers and pass options.

## Test/build signals
TableGen generation should produce GPU attr classes and verifiers without diagnostics. Parser/printer tests should cover `#gpu.kernel_metadata`, `#gpu.kernel_table`, `#gpu.object`, and `#gpu.select_object`; pass tests should verify `gpu-module-to-binary` emits valid object arrays.
