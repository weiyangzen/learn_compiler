# Research: sources/llvm-project/offload/plugins-nextgen/common/include/RPC.h

## Purpose
This header declares the target-independent host-side RPC server interface used by GPU device code to request host services such as `printf`, malloc/free, or plugin-provided callbacks. It is designed to do nothing when the device image does not use the LLVM libc GPU RPC client symbol.

## Important APIs/data structures
- `RPCServerTy` owns per-device RPC buffers, associated `GenericDeviceTy` pointers, callback registration, and lifecycle methods.
- `RPCServerCallbackTy` is a function pointer callback taking an RPC port pointer and lane count and returning a status code.
- `isDeviceUsingRPC` checks device images for `__llvm_rpc_client`.
- `initDevice` allocates host-accessible RPC memory and copies the client descriptor to the device symbol.
- `deinitDevice` releases per-device RPC memory.
- `registerCallback` adds custom opcode handlers before built-in offload/libc handlers.
- `setSleepFunction` lets plugins install sleep/wake hooks for interrupt-driven serving.
- `ServerThread` owns the worker thread, `Running` and `NumUsers` atomics, condition variable, buffer/device array views, callback set, and sleep/wake functions.

## Control flow
The plugin creates one `RPCServerTy` for all plugin devices. When a loaded image contains the RPC client symbol, the device calls `initDevice`, which allocates the RPC server buffer and writes a client descriptor into the device image. `startThread` launches the shared worker if it is not already running.

Users notify the server thread when kernels that may use RPC are active. The worker waits on `CV` until `NumUsers` is nonzero, then loops over registered device buffers under `BufferMutex`, servicing ports until no users remain or shutdown is requested. Shutdown clears `Running`, wakes the thread, invokes the wake hook, and joins.

## Dependencies
The interface depends on `GenericPluginTy`, `GenericDeviceTy`, `GenericGlobalHandlerTy`, and `DeviceImageTy` from the plugin layer, plus LLVM containers and synchronization primitives. The implementation depends on LLVM libc GPU RPC headers and shared RPC opcode definitions.

## Integration points
`GenericDeviceTy::setupRPCServer` calls this class during image loading when the concrete device wants RPC support. Concrete plugins may override `requestedRPCPortCount`, `getRPCNumLanes`, `initRPCDoorbell`, and `deinitRPCDoorbell` to tune server capacity and wake behavior. Custom callback registration lets other subsystems claim opcodes before common offload/libc handling.

## Risks
Thread lifecycle is explicit: `ServerThread` asserts it is not destroyed while running. Buffer and device arrays are shared across the worker and device setup/teardown, so `BufferMutex` must cover mutation and iteration. The device pointers must outlive their RPC registrations. Incorrect `NumUsers` accounting can leave the worker asleep while kernels need service or spinning after work finishes. Callback order matters because the first non-unhandled status wins.

## Test/build signals
Build signals include successful compilation with the LLVM libc GPU RPC headers available. Runtime signals include kernels using device `printf`, device malloc/free through RPC, host-call opcodes, custom callback dispatch, image loads without `__llvm_rpc_client`, and plugin deinitialization while the server thread is idle or active. Stress tests should include multi-device RPC buffers and repeated load/unload cycles.
