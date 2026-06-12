# Research: sources/valgrind/VEX/pub/libvex.h

## Purpose
`libvex.h` is the top-level public interface for LibVEX. It defines the architecture identifiers, hardware capability encodings, cache and ABI metadata, optimizer controls, guest-state layout contract, library initialization API, translation API, translation patching API, statistics hooks, and IR injection control structures.

## Important APIs/data structures
Key enums are `VexArch`, `VexEndness`, `VexCacheKind`, and `VexRegisterUpdates`. Hardware capability macros encode ISA extensions for x86, AMD64, PPC32/PPC64, s390x, ARM, ARM64, and MIPS; helper macros such as `VEX_ARM_ARCHLEVEL`, `VEX_HWCAPS_S390X`, and `VEX_MIPS_CPU_HAS_MIPSR6` decode packed fields. Public pretty-printers include `LibVEX_ppVexArch`, `LibVEX_ppVexEndness`, and `LibVEX_ppVexHwCaps`.

`VexArchInfo` carries guest/host hardware facts such as `hwcaps`, `endness`, cache info, PPC cache-line and `dcbz` details, ARM64 cache-line and DC ZVA details, and ARM64 LLSC fallback needs. `VexAbiInfo` carries platform ABI policy, including stack red zones, AMD64 segment-constant assumptions, PPC red-zone zapping, fallback LL/SC policy, PPC function descriptor handling, and MIPS FP mode. `VexControl` carries optimizer policy: verbosity, optimization level, register-update precision, loop-unroll threshold, guest block length, block chasing, register allocator version, and expression folding.

The translation surface is centered on `VexTranslateArgs`, `VexTranslateResult`, and `VexGuestExtents`. `VexTranslateArgs` specifies guest and host architectures, callback opaque data, guest bytes and address, block-chasing callback, output buffer, instrumentation callbacks, final tidy callback, self-check callback, optional preamble callback, tracing flags, SIGILL diagnostics, profiling, and dispatcher continuation points. `VexGuestLayout` describes guest state size and offsets required by instrumentation. `IRICB` and its payload variants support IR injection/testing setup through `LibVEX_InitIRI`.

## Control flow
A client normally fills defaults with `LibVEX_default_VexArchInfo`, `LibVEX_default_VexAbiInfo`, and `LibVEX_default_VexControl`, customizes the fields for the current guest/host, and calls `LibVEX_Init`. Translation then flows through `LibVEX_Translate`: VEX reads guest bytes, optionally chases blocks via `chase_into_ok`, emits guest extents, lifts to IR, applies `instrument1`, `instrument2`, `finaltidy`, and optimization according to `needs_self_check` and `VexControl`, then writes host bytes and reports status. `LibVEX_FrontEnd` exposes the lift/optimize/instrument portion without final code emission.

Existing translations can later be mutated with `LibVEX_Chain`, `LibVEX_UnChain`, and `LibVEX_PatchProfInc`; each returns a `VexInvalRange` so callers can perform instruction-cache synchronization. Temporary allocation during callbacks uses `LibVEX_Alloc`, whose lifetime is only the current translated block.

## Dependencies
The header depends on `libvex_basictypes.h` for fixed-size types and host word types, and `libvex_ir.h` for `IRSB`, `IRType`, and `IROp`. It also assumes the per-architecture guest-state headers supply layouts matching the `VexGuestLayout` contract and the pseudo-register requirements documented at the end of the file.

## Integration points
This is the primary integration boundary between Valgrind/core clients and LibVEX. Clients supply dispatcher entry points, guest memory bytes, callbacks for chasing/self-checking/instrumentation, and architecture/ABI configuration. Per-guest headers integrate by defining the concrete `VexGuest*State` structs containing `guest_EMNOTE`, `guest_CMSTART`, `guest_CMLEN`, and `guest_NRADDR`. The generated-code conventions document which host register holds the guest-state pointer for each host architecture.

## Risks
Many structures are ABI contracts rather than flexible C structs; changing field order, alignment, or sizes can break generated code and instrumentation offsets. Incorrect `hwcaps` combinations can select unsupported decoders or code generators. `LibVEX_Alloc` misuse outside callbacks can create dangling references. Self-checking and block chasing interact subtly: chasing into an address that should be self-checked can produce a translation with the wrong check policy. Patching functions modify executable bytes and require the caller to honor returned invalidation ranges.

## Test/build signals
Build signals include successful compilation of clients including this header with `libvex_ir.h`, startup type checks performed by `LibVEX_Init`, and per-guest static alignment checks in guest headers. Runtime signals include `VexTransOK`, `VexTransAccessFail`, `VexTransOutputFull`, correct `host_bytes_used`, valid `VexGuestExtents`, stable chaining/unchaining invalidation ranges, and statistics from `LibVEX_ShowStats` and `LibVEX_ShowAllocStats`.
