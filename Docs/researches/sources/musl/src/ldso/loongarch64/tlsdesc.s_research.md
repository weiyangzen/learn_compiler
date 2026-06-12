# Research: sources/musl/src/ldso/loongarch64/tlsdesc.s

## Purpose

Provides architecture-specific TLSDESC resolver assembly for `loongarch64`, bridging the dynamic linker TLS descriptor ABI to musl's runtime resolver conventions.

## Important APIs/Data Structures

Assembly/global symbols: `__tlsdesc_static`, `__tlsdesc_dynamic`.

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
