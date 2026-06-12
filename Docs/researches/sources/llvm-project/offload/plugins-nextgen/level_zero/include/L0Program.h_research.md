# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/include/L0Program.h

## Purpose
This header declares Level Zero program and image abstractions. It handles translation from an offload image to one or more Level Zero modules, dynamic module linking, kernel-name to module mapping, global symbol access, and global handler integration.

## Important APIs/Data Structures
`L0ProgramBuilderTy` owns an `L0DeviceTy`, the input `MemoryBuffer`, a vector of `ze_module_handle_t`, an optional `GlobalModule`, and a `RequiresModuleLink` flag. It declares `addModule`, `linkModules`, `buildModules`, and `getELF`. `L0ProgramTy` derives from `DeviceImageTy`, stores modules, a `KernelsToModuleMap`, owned `L0KernelTy *` entries, and the global module. `L0GlobalHandlerTy` implements generic global metadata lookup, and `isValidOneOmpImage` validates bundled oneAPI/OpenMP image format/version.

## Control Flow
The builder receives an image, builds one or more modules with selected build options and format, links modules when required, and can retrieve a native ELF buffer. `L0DeviceTy::addProgram` consumes the builder's ELF and modules to create an `L0ProgramTy`. `L0ProgramTy::loadModuleKernels` populates kernel-name mappings, `findModuleFromKernelName` locates the module for a launch, and global read/write/address routines access module globals.

## Dependencies
The header depends on `L0Kernel.h`, which brings in Level Zero and generic plugin declarations. It forward-declares `L0DeviceTy` and uses LLVM containers, memory buffers, and error types through included project headers.

## Integration Points
`L0DeviceTy` stores all `L0ProgramTy` instances and calls builder/program methods during binary load and kernel construction. `L0KernelTy` uses `findModuleFromKernelName` to create `ze_kernel_handle_t`. `GenericGlobalHandlerTy` calls `L0GlobalHandlerTy` for OpenMP global metadata operations.

## Risks
Program lifetime must outlive kernels and module handles; `L0ProgramTy` explicitly tracks kernels because the main library does not delete them. Duplicate kernel names across modules can make the map ambiguous if not handled by implementation. Dynamic linking across multiple images depends on `GlobalModules` management in `L0DeviceTy`. Global variable size/address errors surface at runtime through Level Zero.

## Test/Build Signals
Build signals include successful compilation of program, kernel, and device sources. Runtime tests should cover SPIR-V and native module builds, module build-log errors, dynamic linking, kernel-name enumeration, global read/write, image unload cleanup, and oneAPI/OpenMP image version validation.
