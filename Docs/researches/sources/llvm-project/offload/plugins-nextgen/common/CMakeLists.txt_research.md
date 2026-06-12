# Research: sources/llvm-project/offload/plugins-nextgen/common/CMakeLists.txt

## Purpose
This CMake file builds the target-independent object library used by next-generation offload plugins. It also generates shared offload error and info headers from the liboffload TableGen API description so plugin code and liboffload use a common error-code contract.

## Important APIs/Data Structures
- `tablegen(OFFLOAD include/OffloadErrcodes.inc -gen-errcodes ...)` generates plugin-visible error code definitions.
- `tablegen(OFFLOAD include/OffloadInfo.inc -gen-info ...)` generates device information metadata.
- `add_public_tablegen_target(PluginErrcodes)` exposes the generated headers as a dependency.
- `add_library(PluginCommon OBJECT ...)` compiles common sources such as `PluginInterface.cpp`, `GlobalHandler.cpp`, `JIT.cpp`, `RecordReplay.cpp`, `RPC.cpp`, `OffloadError.cpp`, and `Utils/ELF.cpp`.
- Conditional `LIBOMPTARGET_JIT_AMDGPU` and `LIBOMPTARGET_JIT_NVPTX` definitions are added when LLVM is not linked as a dylib and the corresponding backend is available.

## Control Flow
Configuration creates the generated include directory, points `LLVM_TARGET_DEFINITIONS` at `../../liboffload/API/OffloadAPI.td`, emits generated headers, and makes `PluginCommon` depend on `intrinsics_gen`, `PluginErrcodes`, and `OffloadAPI`. It then conditionally maps supported JIT targets to LLVM backend libraries, links libc common utilities for RPC support, applies common compile/link flags, exports include directories, and marks the object library position-independent.

## Dependencies
- LLVM TableGen support and the liboffload `OffloadAPI.td` schema.
- Common plugin source files in `plugins-nextgen/common/src`.
- LLVM target component libraries for AMDGPU and NVPTX JIT paths when enabled.
- `FindLibcCommonUtils` and `llvm-libc-common-utilities` for RPC server support.
- Offload build variables such as `offload_compile_flags`, `offload_link_flags`, `LIBOMPTARGET_LLVM_INCLUDE_DIRS`, `LIBOMPTARGET_BINARY_INCLUDE_DIR`, and `LIBOMPTARGET_INCLUDE_DIR`.

## Integration Points
- Produces `PluginCommon` as an object library consumed by individual target plugins.
- Provides generated headers included by `OffloadError.h` and device information code.
- Defines `TARGET_NAME=PluginInterface` and `DEBUG_PREFIX="PluginInterface"` for the common implementation.
- Keeps the common library non-exported by using `add_library(... OBJECT ...)` instead of `add_llvm_library`.

## Risks
- Generated header paths must stay synchronized with liboffload's API TableGen file; a path or schema change breaks common plugin builds.
- JIT backend support is conditional and disabled under `LLVM_LINK_LLVM_DYLIB`, so behavior varies by LLVM build configuration.
- Missing libc common utilities or target libraries can break RPC or JIT linking.
- Because this is an object library, consumers must provide final link context and compatible compile/link flags.

## Test/Build Signals
- A successful build should produce `include/OffloadErrcodes.inc`, `include/OffloadInfo.inc`, and the `PluginErrcodes` target.
- `PluginCommon` should compile as PIC and include generated and libomptarget headers.
- Build logs should show AMDGPU/NVPTX JIT definitions only when those LLVM targets are in `LLVM_TARGETS_TO_BUILD` and LLVM is not linked as a dylib.
