# Research: sources/valgrind/VEX/priv/guest_x86_helpers.c

## Purpose

`guest_x86_helpers.c` implements Valgrind VEX helper routines for 32-bit x86 guest execution. The file is compiled as host code and supplies functions that generated x86 translations, the IR optimizer, and LibVEX clients use when an x86 instruction or guest-state operation is too subtle, too stateful, or too bulky to inline directly in IR.

The major responsibilities are:

- Computing lazy x86 EFLAGS from `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`.
- Specializing common EFLAGS helper calls into simpler IR expressions for the optimizer.
- Exposing LibVEX accessors for EFLAGS, x87 state, MXCSR, and complete x86 guest-state initialization.
- Converting, saving, restoring, and initializing x87, FXSAVE/FXRSTOR, FSAVE/FRSTOR, and SSE rounding state.
- Emulating selected CPUID profiles and runtime instructions such as RDTSC, port I/O, SxDT, RCL/RCR, decimal adjust operations, MMX helpers, and segment selector translation.
- Describing `VexGuestX86State` layout and precise-memory-exception policy for instrumentation and Memcheck-style definedness tracking.

The file-level contract states that functions called from generated code use the `x86g_` prefix. Non-prefixed internal helpers are local implementation details, while `LibVEX_GuestX86_*` functions are visible to LibVEX clients rather than generated guest code.

## Important APIs/data structures

### EFLAGS helpers

- `x86g_calculate_eflags_all(cc_op, cc_dep1, cc_dep2, cc_ndep)` returns the six OSZACP flag bits for a lazy condition-code operation.
- `x86g_calculate_eflags_c(cc_op, cc_dep1, cc_dep2, cc_ndep)` returns the carry flag only, with fast paths for logic, subtraction, and inc/dec before falling back to full flag calculation.
- `x86g_calculate_condition(cond, cc_op, cc_dep1, cc_dep2, cc_ndep)` returns a `0` or `1` condition result after computing flags and applying the condition-code inversion bit.
- `LibVEX_GuestX86_get_eflags`, `LibVEX_GuestX86_put_eflags`, and `LibVEX_GuestX86_put_eflag_c` expose EFLAGS packing, unpacking, and carry replacement to LibVEX clients.

The core state is the x86 lazy EFLAGS thunk in `VexGuestX86State`: `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`. The helper implementation dispatches on `X86G_CC_OP_*` values declared in `guest_x86_defs.h` and uses `X86G_CC_MASK_*` and `X86G_CC_SHIFT_*` constants for bit placement.

### Translation-time specialization

`guest_x86_spechelper(function_name, args, precedingStmts, n_precedingStmts)` is the optimizer hook. It recognizes calls to `x86g_calculate_condition`, `x86g_calculate_eflags_c`, and `x86g_calculate_eflags_all` when relevant arguments are constants, then returns equivalent VEX IR expressions using `IRExpr_Unop`, `IRExpr_Binop`, and `IRConst_U32/U8`.

`isU32` is the local pattern predicate for constant `U32` arguments. The `precedingStmts` inputs are accepted for the generic specialization interface but are not used by these x86 patterns.

### x87, FPU, and SSE state helpers

- `x86g_calculate_FXAM(tag, dbl)` computes x87 `FXAM` condition bits from an x87 tag and internal 64-bit floating-point value.
- `x86g_dirtyhelper_loadF80le` and `x86g_dirtyhelper_storeF80le` convert between little-endian 80-bit x87 memory format and VEX's internal 64-bit representation.
- `x86g_check_fldcw` and `x86g_create_fpucw` translate native x87 control words to/from VEX rounding modes and emulation warnings.
- `x86g_check_ldmxcsr` and `x86g_create_mxcsr` translate SSE MXCSR to/from VEX rounding modes and emulation warnings.
- `x86g_dirtyhelper_FINIT`, `FXSAVE`, `FXRSTOR`, `FSAVE`, `FRSTOR`, `FSTENV`, and `FLDENV` implement generated-code-visible x87/SSE environment operations.
- `LibVEX_GuestX86_get_x87`, `LibVEX_GuestX86_put_x87`, `LibVEX_GuestX86_get_mxcsr`, and `LibVEX_GuestX86_put_mxcsr` expose state serialization to clients.

The internal `do_put_x87` and `do_get_x87` bridge between `Fpu_State` save images and `VexGuestX86State` fields such as `guest_FPREG`, `guest_FPTAG`, `guest_FTOP`, `guest_FC3210`, and `guest_FPROUND`.

### Miscellaneous generated-code helpers

- `x86g_calculate_RCR` and `x86g_calculate_RCL` return a packed `ULong` with the rotated value in the low 32 bits and updated OSZACP flags in the high 32 bits.
- `x86g_calculate_daa_das_aaa_aas` and `x86g_calculate_aad_aam` implement legacy decimal/ascii adjust instructions using a packed AX-and-flags argument.
- `x86g_dirtyhelper_RDTSC`, `IN`, `OUT`, and `SxDT` use inline assembly on `__i386__` and fallback constants or no-op behavior elsewhere.
- `x86g_dirtyhelper_CPUID_sse0`, `CPUID_mmxext`, `CPUID_sse1`, `CPUID_sse2`, and `CPUID_sse3` write fixed CPUID profile results into `guest_EAX`, `guest_EBX`, `guest_ECX`, and `guest_EDX`.
- `x86g_calculate_mmx_pmaddwd` and `x86g_calculate_mmx_psadbw` implement MMX packed arithmetic helpers.
- `x86g_use_seg_selector` translates a segment selector plus virtual address through supplied LDT/GDT descriptor tables, returning `1ULL << 32` on failure.

### Guest-state layout

- `LibVEX_GuestX86_initialise` zeros and initializes the full `VexGuestX86State`.
- `guest_x86_state_requires_precise_mem_exns` decides whether an offset range overlaps ESP, EBP, or EIP in a way that needs precise memory exceptions.
- `x86guest_layout` describes total state size, stack/frame/instruction pointer offsets, and always-defined guest-state fields.

## Control flow

The EFLAGS path is the densest control-flow area. `x86g_calculate_eflags_all` delegates to `x86g_calculate_eflags_all_WRK`, which switches on `cc_op`. Each `X86G_CC_OP_*` case expands an `ACTIONS_*` macro for the relevant operation and width. Those macros compute carry, parity, auxiliary carry, zero, sign, and overflow from the thunk fields, then return a combined flag mask. Unsupported operation values print diagnostics and call `vpanic`.

`x86g_calculate_eflags_c` first handles common carry-only cases directly: logic returns zero, subtraction compares unsigned operands at the proper width, and 32-bit inc/dec return the preserved carry from `cc_ndep`. All other cases call the full worker and mask out carry.

`x86g_calculate_condition` computes all flags through the same worker, derives `inv = cond & 1`, and switches over paired condition codes. Inverted and non-inverted forms share cases, with the final result computed as `inv` XOR the relevant flag predicate.

`guest_x86_spechelper` counts arguments, then pattern-matches by helper name. For `x86g_calculate_condition`, it specializes many constant `cc_op` and `cond` combinations, especially comparisons after `SUBL/SUBW/SUBB`, zero/sign checks after logic operations, inc/dec zero checks, shift zero checks, and `COPY` cases produced by x87 compare flows. For `x86g_calculate_eflags_c`, it specializes carry after subtraction, addition, logic, inc/dec, and copy. For `x86g_calculate_eflags_all`, it specializes `COPY` to a simple mask. If no pattern matches, it returns `NULL`.

The x87 save/restore flow uses internal adapters. Restore-style paths read an `Fpu_State` or FXSAVE image, call `do_put_x87`, and update guest FP registers, tags, `FTOP`, `FC3210`, and rounding mode while returning any `VexEmNote` warning. Save-style paths call `do_get_x87` to create an x87 image from guest state, then serialize legacy or FXSAVE layouts. FXSAVE/FXRSTOR additionally copy `guest_XMM0` through `guest_XMM7` and translate MXCSR.

CPUID helpers are direct switch tables over `guest_EAX`, with the SSE3 helper also switching on `guest_ECX` for deterministic cache leaf `4`. Each case writes guest general registers with fixed vendor, feature, model, cache, or brand-string data.

Segment selector translation checks selector width, required privilege bits, table-indicator selection, LDT/GDT availability, descriptor table bounds, descriptor base/limit extraction, and a virtual-address limit check. Success returns the base-adjusted linear address in the low 32 bits; failure returns a high-bit sentinel.

Guest-state initialization proceeds by setting host event-check fields, general registers, lazy flags, EIP, x87 state through `FINIT`, SSE rounding and XMM zeros, segment registers and descriptor table pointers, emulation note, cache-modification fields, and syscall metadata.

## Dependencies

The file includes:

- `libvex_basictypes.h`, `libvex_emnote.h`, `libvex_guest_x86.h`, `libvex_ir.h`, and `libvex.h` for VEX scalar types, guest-state structures, emulation notes, IR constructors, and public VEX declarations.
- `main_util.h` and `main_globals.h` for assertions, printing, panic, string comparison, and utility behavior.
- `guest_generic_bb_to_IR.h`, `guest_x86_defs.h`, `guest_generic_x87.h`, and `guest_generic_helpers.h` for decoder integration types, x86 constants/prototypes, x87 save-image conversion, vector lane helpers, and generic arithmetic helpers.

Important external helpers/macros used but not defined here include `convert_f80le_to_f64le`, `convert_f64le_to_f80le`, `abdU8`, `sel8x8_*`, `toUChar`, `toUShort`, `toUInt`, `toBool`, `vassert`, `vpanic`, `vex_printf`, `vex_streq`, `IRExpr_Unop`, `IRExpr_Binop`, and `IRConst_*`.

The file also depends on compiler support for inline x86 assembly when `__i386__` is defined. On non-i386 hosts, several dirty helpers intentionally return fallback values or zero memory rather than executing native instructions.

## Integration points

Generated x86 translations call the `x86g_*` helpers as clean or dirty helper calls. The top-of-file comment warns that changing helper signatures requires corresponding updates in `guest-x86/toIR.c`, because the translator constructs IR calls with these exact parameter lists.

The IR optimizer integrates through `guest_x86_spechelper`. Its specializations are both performance-oriented and definedness-oriented: several patterns mask narrow values or extract only the relevant sign bit so Memcheck does not treat unrelated undefined bits as affecting an architectural condition.

LibVEX clients integrate through `LibVEX_GuestX86_*` functions for complete state initialization, EFLAGS access, x87 state serialization, and MXCSR access. Instrumentation integrates through `x86guest_layout` and `guest_x86_state_requires_precise_mem_exns`, which identify ESP, EBP, EIP, and always-defined ranges.

FPU and SSE helpers integrate with generic x87 conversion code through `Fpu_State` and 80-bit/64-bit conversion helpers. CPUID helpers integrate with frontend CPUID instruction translation and deliberately advertise only fixed synthetic CPU profiles. Segment selector translation integrates with `guest_LDT`, `guest_GDT`, and `VexGuestX86SegDescr` arrays in the guest state.

## Risks

EFLAGS correctness is high risk. The `ACTIONS_*` macros encode width-dependent carry, overflow, auxiliary carry, parity, sign, zero, and undefined-flag approximations. A one-bit error changes branch behavior, conditional moves, arithmetic flag consumers, and definedness propagation.

The lazy-flag thunk contract is fragile. ADC/SBB recover the real second operand by XORing `cc_dep2` with old carry from `cc_ndep`; inc/dec preserve carry from `cc_ndep`; rotate helpers preserve most old flags while updating carry and overflow. Translators must populate these fields exactly as the helper expects.

Specialization correctness is delicate because optimized IR must match runtime helper behavior and VEX IR typing. Some disabled patterns note missing test cases, and active patterns often exist to avoid Memcheck false positives from undefined but irrelevant bits.

x87 and FXSAVE/FXRSTOR behavior is approximate. The implementation converts 80-bit x87 values to a 64-bit internal representation, simplifies tag handling, writes bogus instruction/data pointer fields in save images, and asserts little-endian host layout in several paths.

CPUID is a guest compatibility surface. Advertising a feature that the x86 translator or helper layer does not support can send guest code down unsupported instruction paths; hiding a feature can change guest dispatch behavior. The helper profiles are fixed and not a transparent reflection of host capabilities.

Inline assembly dirty helpers are host-sensitive and sometimes privileged or non-deterministic. `IN`, `OUT`, `SxDT`, and `RDTSC` differ between `__i386__` and other hosts, and port I/O can fault or have side effects on real x86 hosts.

Segment translation has a documented slack limit check because the helper lacks access size. It checks `virtual_addr >= limit`, not `virtual_addr + size - 1 >= limit`, so callers should not treat it as a full architectural bounds check for multi-byte accesses.

## Test/build signals

This research pass did not run a full build or test suite. The source file itself exposes several validation signals:

- Invalid flag operations, condition codes, rotate sizes, decimal opcodes, and SxDT operations use `vpanic` or `vassert`.
- `host_is_little_endian` is asserted before helper paths that assume little-endian x87/FXSAVE layout.
- FPU and SSE control-word validators return packed `VexEmNote` warnings for unmasked exceptions, unsupported x87 precision, SSE flush-to-zero, and denormals-are-zero cases.
- Optional `PROFILE_EFLAGS` instrumentation can count helper usage by operation and condition when enabled at compile time.
- `x86guest_layout` marks `guest_CC_OP` and `guest_CC_NDEP` always-defined while leaving dependency fields tracked, matching the header's Memcheck contract.

Useful focused verification after changes would include flag-helper tests across every `X86G_CC_OP_*` width, carry-only helper equivalence checks, condition-code equivalence between specialized IR and runtime helpers, x87/FXSAVE/FXRSTOR round trips, MXCSR/FPU control-word warning cases, CPUID profile leaf checks, port/SxDT fallback checks on non-i386 hosts, MMX helper arithmetic tests, and segment selector success/failure cases.
