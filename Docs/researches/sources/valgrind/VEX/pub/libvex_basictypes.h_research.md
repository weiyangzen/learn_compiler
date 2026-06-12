# Research: sources/valgrind/VEX/pub/libvex_basictypes.h

## Purpose
`libvex_basictypes.h` defines LibVEX's fixed-width scalar, vector, address, boolean, host-word, and calling-convention types. It is the foundational public header included by the top-level LibVEX API and all guest-state headers.

## Important APIs/data structures
The core scalar typedefs are `UChar`, `Char`, `HChar`, `UShort`, `Short`, `UInt`, `Int`, `ULong`, `Long`, and `SizeT`. `Addr32`, `Addr64`, and host-sized `Addr` represent addresses. `HWord` is an unsigned host-word-sized integer suitable for pointer coercion, while `RegWord` represents general-purpose register width, with special handling for MIPS n32 ABI.

Vector storage is provided by `U128`, `U256`, and convenience unions `V128` and `V256`, exposing 8-, 16-, 32-, and 64-bit lanes. `Bool` is an 8-bit unsigned type with `True` and `False` macros. Inline narrowing helpers include `toBool`, `toUChar`, `toHChar`, `toUShort`, `toShort`, and `toUInt`.

## Control flow
This header has no runtime control flow beyond inline conversion helpers. Its preprocessor control flow detects the host architecture and defines `VEX_HOST_WORDSIZE` and `VEX_REGPARM`. The architecture branches cover x86_64, i386, PowerPC 32/64, ARM, AArch64, s390x, MIPS 32/64 including n32, nanoMIPS, and RISC-V 64.

## Dependencies
There are no included dependencies. The header depends on compiler predefined architecture macros such as `__x86_64__`, `__i386__`, `__powerpc__`, `__aarch64__`, `__mips__`, and `__riscv`, and fails compilation if it cannot establish the host architecture.

## Integration points
Every public LibVEX header relies on these typedefs to avoid ambiguity across host ABIs. Guest-state structs use `UInt`, `ULong`, `U128`, and `U256` to express exact register sizes. `libvex.h` uses `Addr`, `HWord`, `SizeT`, and `Bool` in externally visible APIs, so clients must compile with compatible type sizes.

## Risks
The typedefs assume standard C integer sizes on supported hosts; if a port has unusual `int`, `long`, or pointer widths, the public ABI can be wrong. `HChar` intentionally follows host `char` signedness and should not be used for binary data. Narrowing helpers mask values rather than range-checking them. Unsupported hosts trigger a preprocessor error, so new architectures require explicit additions.

## Test/build signals
The main build signal is successful preprocessing on a recognized host and correct `VEX_HOST_WORDSIZE`. `libvex.h` notes that `LibVEX_Init` checks the stated type sizes at startup, which is the runtime guard for this header's assumptions. Guest-state static assertions indirectly test that vector and scalar typedefs produce expected alignment and size.
