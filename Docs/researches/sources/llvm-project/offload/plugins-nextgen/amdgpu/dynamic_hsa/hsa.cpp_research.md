# Research: sources/llvm-project/offload/plugins-nextgen/amdgpu/dynamic_hsa/hsa.cpp

## Purpose
This file implements a dynamic HSA runtime shim for the AMDGPU plugin. Instead of linking the plugin directly against `libhsa-runtime64`, it resolves the subset of HSA and AMD extension symbols needed by the plugin at runtime using LLVM's dynamic library support.

The shim lets the AMDGPU plugin be built in environments where HSA is not linked at build time, while still calling the real HSA implementation when `hsa_init()` runs.

## Important APIs and Data Structures
The file uses `DLWrap.h` macros to declare and define wrappers:

- `DLWRAP_INITIALIZE()` and `DLWRAP_FINALIZE()` establish the wrapper table.
- `DLWRAP_INTERNAL(hsa_init, 0)` creates an internal pointer for the real `hsa_init`.
- `DLWRAP(symbol, arity)` entries define wrapper exports for each HSA symbol the plugin may call.

The exported function implemented explicitly is:

- `hsa_status_t hsa_init()`: loads the HSA shared library, resolves all wrapper symbols, then calls the real `hsa_init()`.

The local helper is:

- `static bool checkForHSA()`: opens the HSA library and populates every function pointer in the `dlwrap` table.

Important compile-time macros:

- `DYNAMIC_HSA_PATH`: path/name for the HSA shared library, defaulting to `libhsa-runtime64.so`.
- `TARGET_NAME`: required by this source; missing it is a compile error.
- `DEBUG_PREFIX`: debug prefix, defaulting to a target-derived string if not supplied.

## Control Flow
At startup, the wrappers exist but their function pointers are not populated. When a caller invokes `hsa_init()`, this shim calls `checkForHSA()`.

`checkForHSA()` gets `DYNAMIC_HSA_PATH`, calls `llvm::sys::DynamicLibrary::getPermanentLibrary()`, and verifies that the handle is valid. It then iterates the `dlwrap` symbol table. For each symbol name, it calls `getAddressOfSymbol()`. If any symbol is missing, it logs the missing symbol and returns `false`. If found, the address is stored through `*dlwrap::pointer(I) = P`.

If all symbols resolve, `hsa_init()` calls the real HSA initializer through `dlwrap_hsa_init()`. If loading or symbol resolution fails, `hsa_init()` returns `HSA_STATUS_ERROR`.

All other HSA functions named with `DLWRAP(...)` are generated wrappers that dispatch through the populated function pointers.

## Dependencies
This file depends on:

- `llvm/Support/DynamicLibrary.h` for portable shared-library loading and symbol lookup.
- `Shared/Debug.h` for debug logging through `ODBG`.
- `DLWrap.h` for wrapper table generation and forwarding functions.
- Local dynamic HSA headers `hsa.h` and `hsa_ext_amd.h` for declarations, types, and statuses.
- `<memory>` for `std::unique_ptr`.

It assumes the real runtime library exports every symbol listed in the file.

## Integration Points
The AMDGPU plugin CMake file includes this source when the plugin is built for dlopened HSA. In that mode, plugin source includes the local `hsa.h`/`hsa_ext_amd.h` declarations and links to these wrapper definitions instead of to ROCm's imported HSA target.

The wrapper list integrates with `src/rtl.cpp` indirectly: every HSA API the plugin uses must appear in both the local headers and the `DLWRAP` list so calls compile and resolve.

Runtime diagnostics integrate with libomptarget debug logging under `OLDT_Init`, reporting the library load failure, missing symbols, and successful symbol-to-address mappings.

## Risks
The shim requires all listed symbols to exist before `hsa_init()` succeeds. This is stricter than lazy symbol lookup and means older HSA runtimes missing one rarely used symbol can disable the whole plugin.

The wrapper set must stay synchronized with plugin usage and the local headers. If plugin code starts calling a new HSA function but `hsa.cpp` does not wrap it, the dynamic build can fail at link time or runtime depending on how the declaration is introduced.

`DYNAMIC_HSA_PATH` defaults to an unversioned shared library name. Runtime loader configuration must be able to find it, or initialization returns `HSA_STATUS_ERROR`.

The dynamic library handle is created as a permanent library, but the `unique_ptr` wrapper object is local to `checkForHSA()`. Correctness relies on `getPermanentLibrary()` keeping the underlying library loaded after the wrapper object is destroyed.

## Test and Build Signals
Build signals include successful compilation with `TARGET_NAME` defined by CMake and successful generation of all `DLWRAP` wrappers.

Runtime signals include:

- `hsa_init()` returns `HSA_STATUS_SUCCESS` when the real HSA library loads and initializes.
- Debug logs show `Implementing <symbol> with dlsym(<symbol>) -> <address>` for each wrapped symbol.
- Missing library logs `Unable to load library`.
- Missing symbol logs `Unable to find '<symbol>'`.

Dynamic AMDGPU plugin tests should exercise initialization, agent enumeration, queue creation, memory allocation/copy, code object loading, dispatch, profiling, pointer info, and virtual memory APIs to cover the wrapped symbol groups.
