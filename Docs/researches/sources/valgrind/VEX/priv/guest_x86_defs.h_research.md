# Research: sources/valgrind/VEX/priv/guest_x86_defs.h

## Purpose

`guest_x86_defs.h` is the private interface contract for VEX's x86 guest implementation. It is explicitly scoped to the guest-x86 implementation and exposes the x86 decoder entry point, optimizer helper-specialization hook, guest-state layout metadata, helper declarations, EFLAGS/FPU flag masks, lazy EFLAGS thunk operation codes, and x86 condition-code enum.

The header does not implement behavior. Its main purpose is to keep the x86 instruction translator, runtime helper implementation, optimizer, guest-state layout code, and LibVEX client-facing state helpers using the same ABI-like constants and function signatures.

## Important APIs/data structures

- `disInstr_X86(IRSB*, const UChar*, Long, Addr, VexArch, const VexArchInfo*, const VexAbiInfo*, VexEndness, Bool)` converts one x86 instruction into VEX IR and returns a `DisResult`.
- `guest_x86_spechelper(const HChar*, IRExpr**, IRStmt**, Int)` lets the optimizer replace selected x86 helper calls with equivalent IR expressions.
- `guest_x86_state_requires_precise_mem_exns(Int, Int, VexRegisterUpdates)` tells VEX whether a guest-state offset range needs precise memory exceptions.
- `x86guest_layout` exports the `VexGuestLayout` description for `VexGuestX86State`.
- Clean helper declarations cover lazy EFLAGS evaluation, x87/SSE control-word validation, rotate-through-carry, decimal-adjust helpers, segment selector translation, and MMX helpers.
- Dirty helper declarations cover 80-bit x87 memory load/store conversion, CPUID profiles, FPU initialization and environment save/restore, timestamp counter reads, port I/O, descriptor-table reads, and FXSAVE/FXRSTOR-family operations.
- `X86G_CC_SHIFT_*` and `X86G_CC_MASK_*` encode architectural EFLAGS bit positions for overflow, sign, zero, auxiliary carry, carry, parity, ID, alignment check, and direction.
- `X86G_FC_SHIFT_*` and `X86G_FC_MASK_*` encode x87 condition-code bits `C3`, `C2`, `C1`, and `C0`.
- `X86G_CC_OP_*` enumerates lazy EFLAGS thunk operations for copy, add/sub, adc/sbb, logic, inc/dec, shifts, rotates, unsigned multiply, and signed multiply across byte, word, and long widths.
- `X86Condcode` enumerates x86 condition-code predicates from overflow/no-overflow through signed less-or-equal/not-less-or-equal, plus `X86CondAlways` as a hack value.

The key data structure defined by this header is the four-word lazy EFLAGS thunk stored in `VexGuestX86State`: `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_NDEP`. The long comment in the header documents how each `X86G_CC_OP_*` interprets those fields and how Memcheck should see definedness dependencies.

## Control flow

As a header, `guest_x86_defs.h` has no runtime control flow. It defines the dataflow contract that runtime and optimizer code follow.

Translated x86 instructions record flag-setting operations in the four thunk fields instead of eagerly materializing all EFLAGS bits. Later generated helper calls use `CC_OP` to decide how to interpret `CC_DEP1`, `CC_DEP2`, and sometimes `CC_NDEP`. For example, add/sub/mul operations depend on both source operands, logic operations depend on the result and a zero `DEP2`, adc/sbb place the old carry in `NDEP` and also XOR it into `DEP2` for definedness tracking, and inc/dec keep the old carry in `NDEP` so Memcheck does not treat unchanged carry as a dependency of the new arithmetic result.

The declared condition helpers consume the thunk to compute either all OSZACP flags, the carry flag, or a boolean condition. The declared dirty helpers are reached from generated IR when an instruction needs stateful effects, guest memory access, or host-specific behavior that is not modeled as a pure IR expression.

## Dependencies

The header includes `libvex_basictypes.h` for VEX scalar types, `libvex_guest_x86.h` for `VexGuestX86State` and segment descriptor types used by helper signatures, `libvex_emnote.h` for emulation warnings, and `guest_generic_bb_to_IR.h` for `DisResult`.

The declarations depend by type on VEX IR structures (`IRSB`, `IRExpr`, `IRStmt`), architecture metadata (`VexArch`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `VexAbiInfo`), guest layout (`VexGuestLayout`), register-update policy (`VexRegisterUpdates`), and VEX helper calling convention macros such as `VEX_REGPARM`.

The numeric values of `X86G_CC_OP_*`, `X86G_CC_MASK_*`, and `X86Condcode` are shared contracts with `guest_x86_helpers.c` and the x86 instruction translator. They should be treated as internal ABI constants, not arbitrary local enum values.

## Integration points

`disInstr_X86` integrates the x86 frontend with generic basic-block-to-IR conversion. The generated IR calls the `x86g_*` helpers declared here, so helper signature changes must be synchronized with the translator that emits those calls.

`guest_x86_spechelper` integrates with `iropt`: the optimizer receives helper names and arguments and may replace calls such as `x86g_calculate_condition`, `x86g_calculate_eflags_c`, or `x86g_calculate_eflags_all` with direct IR.

`x86guest_layout` and `guest_x86_state_requires_precise_mem_exns` integrate x86 guest state with instrumentation, precise exception decisions, stack/frame/instruction pointer discovery, and Memcheck always-defined ranges. This is tightly coupled to the header's lazy flag definedness rules: `CC_OP` and `CC_NDEP` can be always defined, but `CC_DEP1` and `CC_DEP2` must remain tracked.

The segment selector helper bridges translated segment-override addressing to `VexGuestX86SegDescr` tables supplied in the guest state. FPU and SSE control helpers bridge native x87/MXCSR encodings to VEX rounding modes and `VexEmNote` warnings.

## Risks

The highest-risk area is the lazy EFLAGS ABI. If the translator writes the thunk fields differently than this header describes, runtime flags, conditional branches, conditional moves, and Memcheck definedness behavior can diverge. The comments explicitly require `CC_DEP1` and `CC_DEP2` to be written even when an operation does not logically use both fields, to avoid false undefined-value reports.

Helper prototypes are fragile because generated IR uses these exact names, argument orders, and return packing conventions. Changing a clean or dirty helper declaration without updating translator call construction and helper definitions will produce build failures at best and wrong generated-code calls at worst.

Flag masks and enum values are bit-level architectural contracts. Accidentally changing a shift value or operation number can break saved guest state, optimizer patterns, and helper switch dispatch.

The segment selector declaration returns failure as `1ULL << 32` and success in the low 32 bits. Callers must preserve that packed convention. FPU/SSE validation helpers similarly pack `VexEmNote` in the high 32 bits and a rounding mode in the low 32 bits.

## Test/build signals

Build signals include successful compilation of x86 VEX translation units that include this header and successful linkage against all declared helper definitions in `guest_x86_helpers.c` and decoder definitions elsewhere.

Useful runtime or regression signals include x86 instruction tests for all flag-setting operation families, conditional branches and moves for every `X86Condcode`, carry-only flag consumers, adc/sbb old-carry dependencies, inc/dec carry preservation, rotate-through-carry helpers, x87 environment save/restore, MXCSR/FPU control-word warning cases, segment-override address translation, and CPUID profile behavior.

Memcheck-oriented tests should exercise cases where unused bits or operands are undefined but architecturally irrelevant, especially logic/test sign checks, adc/sbb carry propagation, inc/dec, and copy-style flags produced by x87 compare sequences.
