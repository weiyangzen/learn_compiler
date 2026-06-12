# Research: sources/llvm-project/offload/liboffload/API/Platform.td

## Purpose
This TableGen file defines liboffload platform metadata, backend identifiers, platform info query functions, and platform-wide RPC callback registration.

## Important APIs and Data Structures
It defines typed enum `ol_platform_info_t`, enum `ol_platform_backend_t`, functions `olGetPlatformInfo` and `olGetPlatformInfoSize`, callback typedef `ol_platform_rpc_cb_t`, and `olPlatformRegisterRPCCallback`.

## Control Flow
Platform info follows the standard size/query pattern with typed property metadata. RPC callback registration stores a user callback that is invoked before default RPC opcode handling; non-`RPC_UNHANDLED_OPCODE` returns skip default handling.

## Dependencies
It depends on common handle/result definitions and TableGen classes. The RPC callback contract depends on RPC server semantics outside this file.

## Integration Points
Platforms are selected during initialization and own devices. RPC callback registration connects platform backends to host-call or custom opcode handling.

## Risks
The callback details reference `RPC_UNHANDLED_OPCODE`, which must be defined by the RPC layer included by implementations. Backend enum stability matters for users selecting CUDA, AMDGPU, Level Zero, or host platforms.

## Test and Build Signals
Platform enumeration/info query tests, invalid-platform tests, and RPC callback dispatch tests validate this API.
