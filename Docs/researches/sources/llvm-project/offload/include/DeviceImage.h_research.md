# Research: sources/llvm-project/offload/include/DeviceImage.h

## Purpose
`DeviceImage.h` defines `DeviceImageTy`, a small runtime wrapper around an offload device image and its owning binary descriptor.

## Important APIs and Data Structures
`DeviceImageTy` stores a `std::unique_ptr<llvm::object::OffloadBinary>`, a `__tgt_bin_desc *`, and a `__tgt_device_image`. Its public API exposes `getExecutableImage()`, `getBinaryDesc()`, and `entries()` over `Image.EntriesBegin` to `Image.EntriesEnd`.

## Control Flow
The constructor is declared here and is responsible for normalizing or extracting the executable image. Consumers then query the image and iterate its entries through an LLVM iterator range.

## Dependencies
The header depends on `OffloadEntry.h`, `Shared/APITypes.h`, LLVM ADT iterator utilities, `llvm/Object/OffloadBinary.h`, and standard memory support.

## Integration Points
`PluginManager` stores `DeviceImageTy` objects and exposes them while registering libraries and loading images into devices. `OffloadEntryTy` refers back to `DeviceImageTy` to recover binary descriptor context.

## Risks
The wrapper owns an optional parsed `OffloadBinary` while also storing ABI structs by pointer/value, so lifetime consistency with the original `__tgt_bin_desc` matters. Entry iteration assumes valid begin/end pointers.

## Test and Build Signals
Build validation comes from users that construct `DeviceImageTy` during `__tgt_register_lib` and plugin image loading. Tests that register offload images and launch kernels exercise this path.
