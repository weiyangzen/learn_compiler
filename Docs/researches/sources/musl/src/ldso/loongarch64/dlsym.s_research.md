# Research: sources/musl/src/ldso/loongarch64/dlsym.s

## Purpose

Provides architecture-specific `dlsym` trampoline assembly for `loongarch64`, preserving the caller return address and forwarding to musl's internal `__dlsym` implementation.

## Important APIs/Data Structures

Assembly/global symbols: `dlsym`.

## Control Flow

Control is linear ABI glue: load or preserve call-site state, arrange arguments/registers/stack according to the architecture ABI, then branch to no external branch target found

## Dependencies

Direct includes: none in this file.

Subsystem dependency: dynamic linker internals and the target architecture calling convention.

## Integration Points

Integrated with musl's dynamic loader: public `dl*` functions, weak static-link stubs, architecture trampolines, and `dynlink.h` hooks cooperate so static and dynamic builds expose the same API surface.

## Risks

Assembly ABI risk: register choice, stack alignment, return-address capture, and branch relocation must match the target architecture and dynamic-linker calling convention. Dynamic-linker risk: trampoline behavior is observable through public `dlsym` and TLS access semantics.

## Test/Build Signals

Build signal: assemble/link this file only for the matching architecture and verify exported labels resolve against `__dlsym`/TLS resolver symbols. Runtime signal: dynamic-loader smoke tests for `dlsym`, TLS access, and time64 redirection on that architecture.
