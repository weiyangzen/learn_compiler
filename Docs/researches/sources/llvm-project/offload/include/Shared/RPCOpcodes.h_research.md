# Research: sources/llvm-project/offload/include/Shared/RPCOpcodes.h

## Purpose
This header defines offload-specific RPC opcodes used by the OpenMP device runtime.

## Important APIs and Data Structures
It defines `LLVM_OFFLOAD_RPC_BASE`, helper macro `LLVM_OFFLOAD_OPCODE(n)`, and enum `offload_opcode_t` with `OFFLOAD_HOST_CALL`.

## Control Flow
There is no runtime control flow. The opcode value is created by placing the base character in the high byte and OR-ing the numeric opcode.

## Dependencies
The header is standalone and only relies on C/C++ enum and macro semantics.

## Integration Points
Host/device RPC server code and platform callback registration use this opcode namespace to distinguish offload RPC requests such as host calls.

## Risks
Opcode collisions are possible if other RPC namespaces use the same base encoding. Adding new opcodes requires preserving compatibility with device runtime expectations.

## Test and Build Signals
RPC callback tests and device host-call tests validate that this opcode is recognized consistently by host and device components.
