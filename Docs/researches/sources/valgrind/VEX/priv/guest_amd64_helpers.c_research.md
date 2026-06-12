# Research: sources/valgrind/VEX/priv/guest_amd64_helpers.c

## Purpose

`guest_amd64_helpers.c` implements Valgrind VEX helper routines for AMD64 guest execution. The file is compiled as host code and supplies functions that generated code, the AMD64 front end, the IR optimizer, and LibVEX clients use when an AMD64 instruction's behavior is too large or too stateful to inline directly in IR.

The major responsibilities are:

- Computing lazy `%rflags` values from VEX condition-code thunk fields.
- Specializing common flag-helper calls into simpler IR expressions at translation time.
- Converting, saving, restoring, and initializing x87, FXSAVE/FXRSTOR, XSAVE/XRSTOR, SSE rounding, and FPU control state.
- Emulating CPUID leaves for selected synthetic CPU profiles.
- Providing runtime helpers for RCL/RCR, PCLMUL, RDTSC/RDTSCP, I/O ports, SxDT, RDRAND/RDSEED, MMX/SSE arithmetic, CRC32, BMI bit deposit/extract, SSE4.2 string compare helpers, and AES/AES keygen operations.
- Initializing and describing the whole `VexGuestAMD64State` layout for clients and Memcheck-style definedness tracking.

The file-level contract is explicit: helpers called from generated code use the `amd64g_` prefix, while non-prefixed helpers are internal to this file or visible LibVEX client utilities.

## Important APIs and Data Structures

### RFLAGS helpers

- `amd64g_calculate_rflags_all(cc_op, cc_dep1, cc_dep2, cc_ndep)` returns OSZACP flags for the lazy condition-code operation.
- `amd64g_calculate_rflags_c(...)` returns the carry flag only, with fast paths for `COPY` and logic operations before falling back to full flag calculation.
- `amd64g_calculate_condition(cond, cc_op, cc_dep1, cc_dep2, cc_ndep)` returns a boolean for AMD64 condition codes by computing flags and applying the condition's inversion bit.
- `LibVEX_GuestAMD64_get_rflags`, `LibVEX_GuestAMD64_put_rflags`, and `LibVEX_GuestAMD64_put_rflag_c` expose rflags packing and unpacking to LibVEX clients.

The core data structure is the AMD64 lazy flag thunk: `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP` in `VexGuestAMD64State`. The file uses `AMD64G_CC_OP_*`, `AMD64G_CC_MASK_*`, and `AMD64G_CC_SHIFT_*` constants to encode flag semantics.

### Translation-time specialization

`guest_amd64_spechelper(function_name, args, precedingStmts, n_precedingStmts)` is an optimizer hook. It recognizes calls to `amd64g_calculate_condition` and `amd64g_calculate_rflags_c` with constant operation/condition arguments and returns equivalent IR trees using `IRExpr_Unop`, `IRExpr_Binop`, and `IRConst_*`.

Supporting utilities include `isU64`, `isU64_1_shl_N`, and `isU64_1_shl_N_minus_1`, which identify immediate constants used in compare idioms.

### x87, FXSAVE/FXRSTOR, and XSAVE/XRSTOR

- `amd64g_calculate_FXAM(tag, dbl)` computes x87 FXAM condition flags from a tag and double representation.
- `do_put_x87` and `do_get_x87` bridge native x87 save images (`Fpu_State`) and `VexGuestAMD64State`.
- `amd64g_dirtyhelper_XSAVE_COMPONENT_0` and `amd64g_dirtyhelper_XRSTOR_COMPONENT_0` save/restore the x87 component.
- `amd64g_dirtyhelper_XSAVE_COMPONENT_1_EXCLUDING_XMMREGS` and `amd64g_dirtyhelper_XRSTOR_COMPONENT_1_EXCLUDING_XMMREGS` save/restore MXCSR-related SSE state.
- `LibVEX_GuestAMD64_fxsave` and `LibVEX_GuestAMD64_fxrstor` are client-facing convenience functions for full FXSAVE/FXRSTOR images, including XMM register copies.
- `amd64g_dirtyhelper_FINIT`, `FLDENV`, `FSTENV`, `FNSAVE`, `FNSAVES`, `FRSTOR`, and `FRSTORS` implement x87 environment and legacy save/restore support.
- `amd64g_dirtyhelper_loadF80le` and `storeF80le` convert between 80-bit little-endian x87 memory format and the internal 64-bit FP representation.
- `amd64g_check_ldmxcsr`, `amd64g_create_mxcsr`, `amd64g_check_fldcw`, and `amd64g_create_fpucw` translate native control words to VEX rounding modes and emulation warnings.

These routines depend on `Fpu_State`, `Fpu_State_16`, `VexGuestAMD64State`, `VexEmNote`, `IRRoundingMode`, and helper conversions from the included generic x87 headers.

### CPUID helpers

The CPUID section contains profile-specific dirty helpers:

- `amd64g_dirtyhelper_CPUID_baseline`
- `amd64g_dirtyhelper_CPUID_sse3_and_cx16`
- `amd64g_dirtyhelper_CPUID_sse42_and_cx16`
- `amd64g_dirtyhelper_CPUID_avx_and_cx16`
- `amd64g_dirtyhelper_CPUID_avx2`

Each reads `guest_RAX` and sometimes `guest_RCX`, then writes `guest_RAX/RBX/RCX/RDX` with fixed leaf results. AVX variants accept booleans controlling advertised `F16C`, `RDRAND`, and `RDSEED` bits.

### Miscellaneous instruction helpers

Important generated-code helpers include:

- `amd64g_calculate_RCR` and `amd64g_calculate_RCL`, which compute rotate-through-carry results or updated flags depending on the sign of `szIN`.
- `amd64g_calculate_pclmul`, a carry-less multiply helper returning high or low half.
- `amd64g_dirtyhelper_RDTSC`, `RDTSCP`, `IN`, `OUT`, `SxDT`, `RDRAND`, and `RDSEED`, which use inline assembly on `__x86_64__` and fallback constants/no-ops elsewhere.
- `amd64g_calculate_mmx_pmaddwd`, `amd64g_calculate_mmx_psadbw`, `amd64g_calculate_sse_phminposuw`, CRC32 helpers, `amd64g_calculate_pext`, and `amd64g_calculate_pdep`.
- `amd64g_dirtyhelper_PCMPxSTRx`, which implements SSE4.2 `PCMP{E,I}STR{I,M}` using `V128` arguments in guest state and helper functions `compute_PCMPxSTRx` / `compute_PCMPxSTRx_wide`.
- `amd64g_dirtyhelper_AES` and `amd64g_dirtyhelper_AESKEYGENASSIST`, backed by AES S-boxes, inverse S-boxes, row shifts, MixColumns, inverse MixColumns, `RotWord`, and `SubWord`.

### Guest-state APIs

- `LibVEX_GuestAMD64_initialise` zeros and initializes all AMD64 guest registers, flags, x87 state, AVX/YMM state, exception notes, and syscall metadata.
- `guest_amd64_state_requires_precise_mem_exns` decides whether a state-offset range overlaps registers that need precise memory exceptions.
- `amd64guest_layout` describes `VexGuestAMD64State` size, stack/frame/instruction pointer offsets, and always-defined fields.

## Control Flow

The rflags path is the densest control-flow area. Public helpers call `amd64g_calculate_rflags_all_WRK`, which switches on `cc_op`. Each `AMD64G_CC_OP_*` case expands an `ACTIONS_*` macro for a particular operation and operand width. These macros compute carry, parity, auxiliary carry, zero, sign, and overflow bits from `cc_dep1`, `cc_dep2`, and `cc_ndep`, then return a combined mask. Unsupported `cc_op` values print diagnostics and panic.

`amd64g_calculate_condition` calls the same worker, then switches on `AMD64Cond*` values. Because AMD64 condition code inverses are encoded in bit 0, the helper computes `inv = cond & 1` and XORs it with the relevant flag predicate.

`guest_amd64_spechelper` follows a large pattern-matching flow. It first counts arguments, then handles `amd64g_calculate_condition` with many constant `cc_op`/`cond` combinations, converting flag tests into direct IR comparisons, shifts, masks, and boolean extensions. If no pattern matches it returns `NULL`. It then separately handles `amd64g_calculate_rflags_c`, specializing carry after add/sub/logic/inc/dec where possible.

The x87 save/restore flow uses internal adapters. Save paths call `do_get_x87` to create an `Fpu_State` image from `VexGuestAMD64State`, then serialize either legacy FSAVE or FXSAVE-style layouts. Restore paths read the memory image into a temporary x87 state and call `do_put_x87`, which updates FP registers, tags, `FTOP`, `FC3210`, and `FPROUND`, returning any `VexEmNote` warning from control-word validation.

CPUID helpers are direct switch tables over requested leaves and subleaves. The selected profile fixes the advertised vendor, model strings, cache/topology leaves, and feature bits. AVX profiles patch selected feature bits from helper arguments.

Instruction-specific helpers generally compute one isolated architectural operation. Dirty helpers that need guest state receive a `VexGuestAMD64State*` and write registers or vector slots directly; clean helpers return pure scalar results.

At the end of the file, initialization and layout description flow from whole-state setup (`LibVEX_GuestAMD64_initialise`) into register exception policy (`guest_amd64_state_requires_precise_mem_exns`) and static layout metadata (`amd64guest_layout`).

## Dependencies

The file includes:

- `libvex_basictypes.h` for fixed-width VEX integer and boolean types.
- `libvex_emnote.h` for emulation warning values.
- `libvex_guest_amd64.h` for `VexGuestAMD64State`.
- `libvex_ir.h` and `libvex.h` for IR construction and client-facing VEX types.
- `main_util.h` and `main_globals.h` for assertions, panic, printing, and utility behavior.
- `guest_generic_bb_to_IR.h`, `guest_amd64_defs.h`, `guest_generic_x87.h`, and `guest_generic_helpers.h` for AMD64 constants, x87 conversion structures/functions, vector helpers, and generic instruction helpers.

Important external functions/macros used but not defined in this file include `convert_f80le_to_f64le`, `convert_f64le_to_f80le`, `compute_PCMPxSTRx`, `compute_PCMPxSTRx_wide`, `abdU8`, `sel8x8_*`, `toUChar`, `toUShort`, `toUInt`, `toBool`, `vassert`, `vpanic`, `vex_printf`, `vex_streq`, and IR constructors such as `IRExpr_Binop`.

The file also depends on the host compiler supporting the inline assembly sequences used for privileged or CPU-specific helpers when `__x86_64__` is defined.

## Integration Points

Generated AMD64 translations call `amd64g_*` helpers as clean or dirty helper calls. The comments warn that changing helper signatures requires matching changes in `guest-amd64/toIR.c` because the frontend builds IR calls with these exact parameter lists.

The IR optimizer integrates through `guest_amd64_spechelper`, which maps helper-call names to simpler IR expressions. This is performance-sensitive and also affects definedness behavior: several specializations intentionally mask or shift out irrelevant bits so Memcheck does not report undefined bits that do not affect the architectural condition.

LibVEX clients integrate through `LibVEX_GuestAMD64_*` functions for state initialization, rflags access, and FXSAVE/FXRSTOR-style serialization. Tooling that inspects guest state relies on `amd64guest_layout` and `guest_amd64_state_requires_precise_mem_exns` to understand stack pointer, frame pointer, instruction pointer, and always-defined ranges.

The CPUID helpers integrate with frontend CPUID instruction translation. They intentionally expose only features that VEX claims to support and can mask real host capabilities such as XSAVEOPT or FSGSBASE to avoid advertising instructions not implemented by this helper/front-end combination.

The SSE4.2 and AES helpers integrate via guest-state offsets, not typed register names. Callers must provide correct offsets for source and destination vector registers; the helpers cast `VexGuestAMD64State* + offset` to `V128*` and operate in place.

## Risks

RFLAGS correctness is high risk. The `ACTIONS_*` macros encode subtle width-dependent overflow, carry, sign, and undefined-flag behavior. A one-bit mistake affects branches, conditional moves, arithmetic flag consumers, and Memcheck definedness propagation.

Helper signatures are ABI-like contracts with generated IR. Renaming or changing parameter types for `amd64g_*` helpers without updating translation code will miscompile generated helper calls.

Translation-time specializations are semantically delicate. They must match the runtime helpers exactly while also preserving VEX IR typing and Memcheck definedness expectations. Several disabled patterns note lack of test cases, and some active patterns exist specifically to avoid false positives from undefined low bits.

x87 and FXSAVE/FXRSTOR support has approximation risks. The file converts 80-bit x87 values to a 64-bit internal representation, simplifies tag words, and marks some fields as bogus or not written because real hardware behavior is hard to reproduce exactly. Endianness is asserted as little-endian in several paths.

CPUID is a compatibility surface. Feature bits must not advertise instructions that the translator/runtime cannot actually handle. Conversely, hiding or altering features can change guest program dispatch paths. AVX and AVX2 helpers deliberately suppress XSAVEOPT, and AVX2 suppresses FSGSBASE.

Inline assembly dirty helpers are host-sensitive and sometimes privileged or non-deterministic. `IN`, `OUT`, `SxDT`, `RDTSC`, `RDTSCP`, `RDRAND`, and `RDSEED` behave differently on non-AMD64 hosts and may fault or expose host-specific values on AMD64 hosts.

Vector helpers that use raw guest-state offsets assume the frontend validated opcodes, immediates, and offsets. `amd64g_dirtyhelper_PCMPxSTRx` asserts that the opcode is in the expected range and that the lower computation helper handled the immediate combination.

AES tables and finite-field operations are compact but brittle. Errors in S-box tables, row-shift maps, or `ff_mul` tables would silently corrupt AES instruction emulation.

## Test and Build Signals

This report did not run a full build or test suite. The source file itself exposes several local validation signals:

- Many helper entry points are annotated as `CALLED FROM GENERATED CODE`, `CLEAN HELPER`, or `DIRTY HELPER`, which documents expected purity and side effects.
- Unsupported `cc_op`, condition-code, rotate-size, SxDT operation, AES opcode, and unhandled PCMP cases call `vpanic` or `vassert`, making invalid frontend/helper integration fail loudly.
- `host_is_little_endian` is asserted before x87/FXSAVE paths that assume little-endian memory layout.
- CPUID AVX helpers assert that boolean feature arguments are one-bit values.
- Control-word validators return encoded `VexEmNote` warnings for unsupported SSE/x87 exception masks, denormals modes, flush-to-zero, or precision settings.
- The file contains optional `PROFILE_RFLAGS` instrumentation that can count flag helper usage by operation and condition when compiled with profiling enabled.

Useful focused verification after changes would include:

- Unit or regression tests for flag calculations across all `AMD64G_CC_OP_*` widths, especially ADC/SBB, multiply, shifts, rotates, BMI, and ADX cases.
- IR optimization checks that specialized expressions from `guest_amd64_spechelper` match `amd64g_calculate_condition` and `amd64g_calculate_rflags_c`.
- x87/FXSAVE/FXRSTOR round-trip tests covering empty/non-empty tags, `FTOP`, control-word rounding modes, and warning cases.
- CPUID leaf tests for each advertised CPU profile and optional `F16C`/`RDRAND`/`RDSEED` feature toggles.
- Instruction tests for PCMPxSTRx, AES/AESKEYGENASSIST, PCLMUL, CRC32, PDEP/PEXT, RDRAND/RDSEED, and rotate-through-carry helpers.
