# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/src/L0Program.cpp

## Purpose
Implements Level Zero program/module construction, image format parsing, oneAPI OpenMP ELF note validation, module linking, symbol lookup, global variable access, and kernel-name indexing.

## Important APIs/Data Structures
- `L0ProgramBuilderTy::buildModules`, `addModule`, `linkModules`, `getELF`
- `isValidOneOmpImage`
- `L0ProgramTy::getSymbolDeviceAddr`, `readGlobalVariable`, `writeGlobalVariable`, `loadModuleKernels`
- `L0GlobalHandlerTy::getGlobalMetadataFromDevice`

## Control Flow
The builder accepts nested `OffloadBinary`, raw SPIR-V object, or ELF-wrapped SPIR-V/native sections with `INTELONEOMPOFFLOAD` notes. It combines build options, translates selected driver flags to backend flags, chooses SPIR-V or native module format, creates modules with specialization constants, detects imports, and links modules when required. Symbol access searches globals/functions across modules, and kernel loading maps kernel names to owning modules.

## Dependencies
- Level Zero module APIs including `zeModuleCreate`, `zeModuleDynamicLink`, `zeModuleGetNativeBinary`, `zeModuleGetGlobalPointer`, `zeModuleGetFunctionPointer`, `zeModuleGetKernelNames`, `zeModuleDestroy`.
- LLVM `MemoryBuffer`, ELF object support, `OffloadBinary`, and `identify_magic`.

## Integration Points
- Called from `L0DeviceTy::loadBinaryImpl` during image load.
- `L0KernelTy::buildKernel` depends on the kernel-to-module map.
- Global reads/writes support mapping metadata and ctor/dtor setup.

## Risks
- Malformed ELF notes reject or skip images.
- Split-kernel support is restricted for SPIR-V format.
- Module-link state depends on Level Zero module properties and global module arrays.
- Build-log details are not deeply surfaced beyond errors.

## Test/Build Signals
JIT tests, indirect-function tests, libc ctor/dtor tests, and all image-loading tests exercise this path indirectly.
