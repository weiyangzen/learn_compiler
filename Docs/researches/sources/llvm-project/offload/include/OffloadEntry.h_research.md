# Research: sources/llvm-project/offload/include/OffloadEntry.h

## Purpose
`OffloadEntry.h` defines `OffloadEntryTy`, a runtime wrapper around a compiler-generated offloading entry associated with a device image.

## Important APIs and Data Structures
`OffloadEntryTy` stores references to `DeviceImageTy` and `llvm::offloading::EntryTy`. It exposes `isGlobal()`, `getSize()`, `getnAddress()`, `getName()`, `getNameAsCStr()`, `getBinaryDescription()`, `isLink()`, and `hasFlags()`.

## Control Flow
The wrapper is constructed from a device image and entry reference. Queries inspect entry size, address, symbol name, and OpenMP declare-target flags without owning the underlying entry.

## Dependencies
It depends on `Shared/APITypes.h`, `omptarget.h`, LLVM `StringRef`, and the forward-declared `DeviceImageTy`.

## Integration Points
Device objects store offload entries by name, use them when loading binaries and launching kernels, and check flags such as `OMP_DECLARE_TARGET_LINK`.

## Risks
The API relies on the lifetime of the referenced `EntryTy` and `DeviceImageTy`. The method name `getnAddress()` appears unusual and could be mistaken for a typo, but changing it would affect callers.

## Test and Build Signals
Successful registration and lookup of target entries during kernel launches and global mapping are the relevant behavioral signals.
