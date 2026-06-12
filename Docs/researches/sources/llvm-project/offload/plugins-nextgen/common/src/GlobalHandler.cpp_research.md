# Research: sources/llvm-project/offload/plugins-nextgen/common/src/GlobalHandler.cpp

## Purpose
This implementation provides target-independent global symbol handling for device images and device memory. It can parse ELF images, find symbols, move global data between host and device, read constants directly from an image, and collect GPU profiling sections for host-side profile output.

## Important APIs/data structures
- `GenericGlobalHandlerTy::getELFObjectFile` constructs an LLVM ELF object file from `DeviceImageTy`.
- `moveGlobalBetweenDeviceAndHost` has an overload that first discovers device metadata and another that performs `dataSubmit` or `dataRetrieve`.
- `isSymbolInImage` probes ELF symbols without surfacing lookup errors.
- `getGlobalMetadataFromImage` resolves symbol pointer and size inside the image buffer.
- `readGlobalFromImage` copies image-resident global bytes into host storage after size validation.
- `readProfilingGlobals` reads compiler-rt profiling section metadata and device-side section contents.
- `GPUProfGlobals::dump`, `write`, and `empty` inspect and emit collected GPU profiling data.

## Control flow
Global movement starts from a host `GlobalTy`, resolves the matching device global with `getGlobalMetadataFromDevice`, then transfers bytes with the generic device copy APIs. Image-only reads parse the ELF image, find the symbol, compute its file-buffer address, validate size and bounds, then `memcpy` to host memory.

Profiling collection checks for the instrumented profile bounds-table symbol. If present, it reads the table from the device, retrieves the names, counters, and data sections using table start/stop addresses, computes the device counter delta, reads the profiling version, and later writes a host raw profile layout through `__llvm_write_custom_profile`.

## Dependencies
This file depends on `GlobalHandler.h`, `PluginInterface.h`, `Utils/ELF.h`, shared pointer utilities, LLVM object support, LLVM profile data structures, and compiler-rt profile writer symbols. Data movement depends on `GenericDeviceTy::dataSubmit` and `dataRetrieve`.

## Integration points
Kernel initialization uses image reads to load kernel environment globals. Plugin global lookup uses device metadata to return device symbol pointers. RPC setup uses `isSymbolInImage` and device metadata for `__llvm_rpc_client`. Device unload calls `readProfilingGlobals` and writes profile output if profiling data exists.

## Risks
ELF parse errors are swallowed in `isSymbolInImage`, which is useful for probes but can hide malformed image diagnostics. Image symbol bounds checking assumes the resolved pointer plus size is inside the image; off-by-one behavior around the end address is important. Profiling support requires compiler-rt's custom profile writer symbol to be linked, otherwise profile write fails. Device profiling reads assume table addresses and sizes are valid device pointers.

## Test/build signals
Tests should include reading kernel environment symbols from ELF images, missing symbols, wrong-size globals, device-to-host and host-to-device global transfers, RPC marker detection, and GPU PGO unload flows with empty and non-empty profiling globals. Build signals include linking with LLVM profile data support and successful compilation for plugins using generic global handling.
