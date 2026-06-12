# Research: sources/llvm-project/offload/plugins-nextgen/common/include/Utils/ELF.h

## Purpose
This header declares common ELF helper functions used by target plugins to identify compatible binaries and locate symbols inside device images.

## Important APIs/data structures
- `utils::elf::isELF` checks whether a memory buffer has an ELF magic kind accepted by LLVM.
- `utils::elf::getTargetMachine` returns the host compilation target's ELF `e_machine` value.
- `utils::elf::checkMachine` validates that an object is a supported 64-bit ELF executable/shared object for a requested machine value.
- `utils::elf::getSymbolAddress` maps an `ELFSymbolRef` to a pointer within the file buffer.
- `utils::elf::getSymbol` finds a named symbol in an ELF object, preferring hash tables and falling back to symbol-table search.

## Control flow
Callers first test an image with `isELF`, then use `checkMachine` to determine whether the ELF machine and ABI are compatible with a plugin. Global and RPC code builds an `ObjectFile`, calls `getSymbol`, and then calls `getSymbolAddress` when it needs the symbol's bytes in the image.

## Dependencies
The declarations depend on LLVM object-file classes: `llvm::object::ELFSymbolRef`, `ObjectFile`, `ELFObjectFile`, and `llvm::Expected`. The implementation uses LLVM ELF parsing and binary magic support.

## Integration points
`GenericPluginTy::checkELFImage` uses `checkMachine`. `GenericGlobalHandlerTy` uses `getSymbol` and `getSymbolAddress` to inspect device images for globals, kernel environments, profiling tables, and the RPC client marker. This file is shared by all target plugins rather than CUDA-specific code.

## Risks
The API intentionally supports only 64-bit ELF objects in the implementation. Symbol-address lookup rejects `SHT_NOBITS`, so callers cannot read uninitialized data from the image buffer. Compatibility decisions depend on LLVM's ELF constants and target ABI checks; incomplete support for new CUDA or AMDGPU ABI versions can reject otherwise valid images until updated.

## Test/build signals
Tests should cover ELF and non-ELF buffers, 64-bit little- and big-endian objects, unsupported 32-bit objects, CUDA and AMDGPU ABI validation, symbol lookup through GNU hash, SysV hash, and full symbol table fallback, plus invalid section offsets and missing symbols. Build signals include all plugin compatibility checks compiling against this common header.
