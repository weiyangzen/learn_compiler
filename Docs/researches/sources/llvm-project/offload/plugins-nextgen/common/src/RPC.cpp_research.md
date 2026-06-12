# Research: sources/llvm-project/offload/plugins-nextgen/common/src/RPC.cpp

## Purpose
This file implements the host RPC server that services requests from GPU-side LLVM libc/offload RPC clients. It handles common offload opcodes, chains custom callbacks, manages per-device RPC buffers, and runs a background worker thread while RPC-using kernels are active.

## Important APIs/data structures
- `handleOffloadOpcodes<NumLanes>` implements `LIBC_MALLOC`, `LIBC_FREE`, and `OFFLOAD_HOST_CALL`.
- The runtime `handleOffloadOpcodes` dispatches only lane counts 1, 32, and 64.
- `runServer` creates an `rpc::Server`, opens a port, runs registered callbacks, then common offload opcodes, then libc opcode handling.
- `RPCServerTy::ServerThread::{startThread, shutDown, run}` implement worker lifecycle and polling/sleep behavior.
- `RPCServerTy::initDevice` allocates RPC memory, initializes optional doorbell data, writes the device `rpc::Client`, and registers the buffer/device pair.
- `registerCallback` and `setSleepFunction` mutate server behavior under `BufferMutex`.

## Control flow
When a device image uses `__llvm_rpc_client`, `initDevice` allocates a target host allocation sized by lane count and requested port count, initializes doorbell metadata, finds the device client global, copies a `rpc::Client` descriptor to the device, and records the buffer and device pointer. `startThread` launches the worker once.

The worker waits until `NumUsers` is positive. While work is active, it sleeps or uses the plugin-provided idle hook when no client was active in the previous pass, locks the buffer table, and tries to service each registered device. `runServer` handles one open port per pass and returns success, unhandled, or error status; unhandled/invalid opcodes are reported but do not stop the worker.

## Dependencies
The file depends on `RPC.h`, `PluginInterface.h`, shared debug and RPC opcode headers, and LLVM libc GPU RPC headers (`shared/rpc.h`, `shared/rpc_opcodes.h`, `shared/rpc_server.h`). It uses generic device allocation/free and data transfer APIs.

## Integration points
`GenericDeviceTy::setupRPCServer` calls `isDeviceUsingRPC`, `initDevice`, and `startThread`. Concrete devices supply `requestedRPCPortCount`, `getRPCNumLanes`, and optional doorbell initialization. Device synchronization or launch paths are expected to notify/finish server usage through `ServerThread` when kernels needing RPC are running.

## Risks
Unsupported lane counts return `RPC_ERROR`, so targets must use 1, 32, or 64 lanes unless this dispatch is extended. Allocation and doorbell initialization failures after partial setup need careful cleanup by callers or future changes. `OFFLOAD_HOST_CALL` allocates per-lane argument buffers and must delete them on the send path; abnormal protocol failures could risk leaks. The worker holds `BufferMutex` while iterating devices and running server work, so callback behavior should avoid reentrant mutations that would deadlock.

## Test/build signals
Tests should run device malloc/free through RPC, host-call opcodes, libc RPC opcodes such as printf, multi-device server registration, shutdown while idle, and invalid opcode handling. Build coverage requires the LLVM libc RPC headers and all common opcodes to match between host and device.
