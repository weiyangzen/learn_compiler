# Research: sources/llvm-project/offload/plugins-nextgen/common/include/JIT.h

## Purpose
`JIT.h` declares target-independent infrastructure for compiling LLVM bitcode offload images into loadable device objects at runtime. It also defines caching and environment-variable controls for replacing or dumping intermediate JIT artifacts.

## Important APIs/Data Structures
- `JITEngine` is constructed for a target `Triple::ArchType`.
- `process(StringRef Image, target::plugin::GenericDeviceTy &Device)` returns the original image for non-bitcode input or a generated object buffer for bitcode.
- `PostProcessingFn` lets a target device run additional processing after backend code generation, such as linking or wrapping the generated object.
- Private methods `compile`, `getOrCreateObjFile`, `backend`, `opt`, and `codegen` split module parsing, caching, optimization, and code generation responsibilities.
- `ComputeUnitInfo` owns an `LLVMContext` per compute-unit kind, and `ComputeUnitMap` caches these records by target CPU string such as `gfx90a` or `sm_80`.
- Environment controls include `LIBOMPTARGET_JIT_REPLACEMENT_OBJECT`, `LIBOMPTARGET_JIT_REPLACEMENT_MODULE`, `LIBOMPTARGET_JIT_PRE_OPT_IR_MODULE`, `LIBOMPTARGET_JIT_POST_OPT_IR_MODULE`, `LIBOMPTARGET_JIT_OPT_LEVEL`, and `LIBOMPTARGET_JIT_SKIP_OPT`.

## Control Flow
The plugin passes an image and device to `process`. If the image is bitcode, the engine selects or creates cached state for the device compute unit kind, optionally applies replacement inputs from environment variables, runs LLVM optimization unless skipped, emits target code with a `TargetMachine`, invokes target-specific post-processing when needed, and returns a memory buffer suitable for device image loading.

## Dependencies
- LLVM IR, analysis, target machine, triple, memory buffer, string map, and error support.
- Generic device interface for the target compute-unit kind and post-processing hook.
- Shared environment variable wrappers and utilities.
- C++ functional, memory, mutex, and string support.

## Integration Points
- Used by generic plugin loading paths before target-specific image loading.
- Target devices such as AMDGPU can supply post-processing through `GenericDeviceTy::doJITPostProcessing`, which may invoke an external linker.
- Conditional build definitions from `common/CMakeLists.txt` determine whether AMDGPU or NVPTX JIT backends are available.

## Risks
- JIT support depends on LLVM backend availability in the current build configuration.
- Cache keys are compute-unit strings; incorrect device CPU naming can cause wrong-code or missed reuse.
- Environment replacement files are powerful debug hooks and can bypass normal compilation assumptions.
- The per-compute-unit `LLVMContext` map is mutex-protected, but downstream target post-processing may involve filesystem and external tool failures.

## Test/Build Signals
- Build should define `LIBOMPTARGET_JIT_AMDGPU` or `LIBOMPTARGET_JIT_NVPTX` only when the backend is linked.
- Tests should cover non-bitcode passthrough, bitcode compilation, replacement object/module variables, optimization-level controls, pre/post optimization dumps, and target post-processing failures.
- Runtime signals include successful object buffer generation for a device compute-unit kind and clear LLVM errors for unsupported targets or malformed bitcode.
