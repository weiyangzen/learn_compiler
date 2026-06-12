# Research: sources/valgrind/VEX/priv/guest_amd64_defs.h

## Purpose
`guest_amd64_defs.h` is the private VEX interface for AMD64 guest translation and helper support. It declares the AMD64 instruction decoder entry point, optimizer hooks, guest-state layout, arithmetic/flag helpers, dirty helpers for architectural side effects, and condition-code constants.

## Important APIs/Data Structures
- `disInstr_AMD64(...)` converts one AMD64 guest instruction into VEX IR and returns a `DisResult`.
- `guest_amd64_spechelper(...)` lets the optimizer specialize AMD64 helper calls.
- `guest_amd64_state_requires_precise_mem_exns(...)` declares guest-state regions needing precise memory exceptions.
- `amd64guest_layout` describes AMD64 guest-state layout to VEX and instrumentation clients.
- Clean helpers compute flags, conditions, FXAM, rotates through carry, carry-less multiply, x87/MXCSR validation/creation, MMX/SSE helpers, CRC32, `pext`, and `pdep`.
- Dirty helpers model stateful or memory/IO behavior: x87 environment save/restore, F80 load/store, CPUID variants, FINIT, XSAVE/XRSTOR components, RDTSC/RDTSCP, IN/OUT, descriptor table operations, RDRAND/RDSEED, PCMPxSTRx, AES, and AESKEYGENASSIST.
- Flag masks define RFLAGS and x87 status bits, while the `AMD64G_CC_OP_*` enum encodes lazy condition-code operation kinds.
- `AMD64Condcode` enumerates AMD64 condition codes plus `AMD64CondAlways`.

## Control Flow
As a header, it declares interfaces rather than implementing flow. The intended control path is: the generic guest-to-IR engine calls `disInstr_AMD64`; the decoder emits IR that stores lazy condition-code thunks or calls clean/dirty helpers; optimizer code can consult `guest_amd64_spechelper`; runtime-generated code invokes helpers for operations that are too complex or stateful to inline.

The condition-code scheme stores `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_NDEP` in guest state, delaying RFLAGS computation until a consumer needs flags. The comments document how dependency tracking is shaped for Memcheck: `CC_DEP1` and `CC_DEP2` carry definedness dependencies, while `CC_OP` and `CC_NDEP` are treated specially.

## Dependencies
It includes `libvex_basictypes.h`, `libvex_emnote.h`, `libvex_guest_amd64.h`, and `guest_generic_bb_to_IR.h`. It depends on VEX IR types (`IRSB`, `IRExpr`, `IRStmt`), architecture metadata (`VexArchInfo`, `VexAbiInfo`), guest-state type `VexGuestAMD64State`, and implementation definitions in AMD64 translator/helper C files.

## Integration Points
This private header connects `guest_amd64_toIR.c`, `guest_amd64_helpers.c`, the generic VEX block translator, the IR optimizer, and Valgrind instrumentation such as Memcheck. `VEX/Makefile.am` lists it as a private header, and `genoffsets.c` includes the public AMD64 guest-state header whose layout must agree with these helper expectations.

## Risks
- Lazy flag dependency rules are correctness-sensitive for both execution and Memcheck false-positive/false-negative behavior.
- Dirty helper declarations encode side effects through comments and calling conventions; mismatches between decoder assumptions and helper implementation can corrupt guest state.
- CPUID helper variants expose feature sets; incorrect selection changes the guest-visible CPU model.
- SIMD/AES/PCMPxSTRx helpers use guest-state offsets, so layout changes must stay synchronized with generated offsets and public state structures.

## Test/Build Signals
Build signals are successful compilation of AMD64 VEX translator/helper objects and linking of `libvex-*-*.a`. Behavioral signals include AMD64 instruction translation tests, Valgrind regression tests under Memcheck, CPUID feature tests, x87/SSE/AVX/AES/CRC/BMI instruction coverage, and definedness tests around flags, ADC/SBB, INC/DEC, rotates, and helper calls.
