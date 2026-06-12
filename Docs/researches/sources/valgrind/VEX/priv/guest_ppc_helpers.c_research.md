# Research: sources/valgrind/VEX/priv/guest_ppc_helpers.c

## Purpose

This file implements PPC32/PPC64 helper functions and guest-state metadata for VEX. It contains host-executed helpers emitted by the PPC translator, client-visible functions for packing and unpacking condition/state registers, state initialization routines, precise-memory-exception predicates, and `VexGuestLayout` descriptions. It covers both deterministic clean helpers and dirty helpers that read host hardware, mutate guest state, or depend on PPC ISA availability.

## Important APIs and Data Structures

- Dirty scalar helpers include `ppcg_dirtyhelper_MFTB`, `ppc32g_dirtyhelper_MFSPR_268_269`, `ppc32g_dirtyhelper_MFSPR_287`, `darn_dirty_helper`, and `copy_paste_abort_dirty_helper`.
- Vector dirty helpers include `ppc32g_dirtyhelper_LVS`, `ppc64g_dirtyhelper_LVS`, `vector_gen_pvc_*_mask_dirty_helper`, and the VSX matrix GER helpers.
- Clean helpers include `generate_C_FPCC_helper`, `generate_DFP_FPRF_value_helper`, BCD/decimal conversion helpers, `population_count64_helper`, mask extract/count/deposit helpers, `vector_evaluate64_helper`, and `vbpermq_clean_helper`.
- ACC and VSX access helpers include `write_VSX_entry`, `write_ACC_entry`, and `get_ACC_entry`.
- Floating conversion helpers use `union convert_t` to reinterpret between integer, float, double, and bfloat/half representations.
- Client-visible state functions include `LibVEX_GuestPPC32_get_CR`, `LibVEX_GuestPPC64_get_CR`, `LibVEX_GuestPPC32_put_CR`, `LibVEX_GuestPPC64_put_CR`, `LibVEX_GuestPPC32_get_XER`, `LibVEX_GuestPPC64_get_XER`, `LibVEX_GuestPPC32_put_XER`, `LibVEX_GuestPPC64_put_XER`, `LibVEX_GuestPPC32_initialise`, and `LibVEX_GuestPPC64_initialise`.
- `ppc32Guest_layout` and `ppc64Guest_layout` describe stack/frame/IP offsets and always-defined guest-state fields.

## Control Flow

The helper file is organized as independent routines invoked from generated code or VEX clients. Hardware-backed dirty helpers compile inline assembly only under feature macros such as `__powerpc__`, `HAS_DARN`, `HAS_ISA_3_00`, or `HAS_XSCVHPDP`, with fallback values on unsupported hosts. Load-vector-shift helpers build reference byte vectors and write shifted 128-bit values into the PPC guest state, with PPC64 endianness handling.

Clean scalar helpers compute derived PPC architectural values: floating classification bits, DFP FPRF fields, BCD validity and increment, decimal format conversions, population counts, bit extraction/deposit under masks, boolean vector evaluation, and byte-permute results. The vector PCV helpers branch on immediate modes for big-endian expansion, big-endian compression, little-endian expansion, and little-endian compression, then write a computed 128-bit permutation control vector into a VSX register.

The VSX matrix GER helpers decode packed instruction masks, fetch ACC entries from the PPC64 guest state, extract source elements using IBM numbering conventions, apply product masks and prefix masks, compute integer or floating multiply-add results, optionally add or negate accumulator values, and write updated ACC rows back. Later routines pack/unpack CR and XER fields, initialize all PPC guest-state fields to architectural defaults, decide whether offset ranges require precise memory exceptions, and publish layout metadata.

## Dependencies

- `libvex_guest_ppc32.h` and `libvex_guest_ppc64.h` define guest-state fields and sizes.
- `libvex_ir.h`, `libvex.h`, `main_util.h`, and `main_globals.h` provide VEX core types, assertions, utility conversions, and runtime context.
- `guest_generic_bb_to_IR.h` and `guest_ppc_defs.h` align the implementation with frontend declarations and helper constants.
- Host compiler and assembler support for PPC inline assembly is needed for native hardware helpers; feature macros gate ISA-specific instructions.

## Integration Points

The PPC translator emits calls to this file for instructions that are easier or only possible to implement as C helpers. Dirty helpers receive `VexGuestPPC32State` or `VexGuestPPC64State` pointers when they mutate guest vector/ACC state. Client-visible CR/XER packing functions bridge VEX's split internal state representation and native PPC register formats. `LibVEX_GuestPPC32_initialise` and `LibVEX_GuestPPC64_initialise` are part of guest-state lifecycle setup. The `ppc32Guest_layout` and `ppc64Guest_layout` objects integrate with Memcheck, instrumentation, and register-update precision logic.

## Risks

- Helper signatures are consumed by generated code, so changes can break translation if the PPC decoder is not updated in lockstep.
- Several helper paths depend on host ISA feature macros and inline assembly; fallback behavior may be correct for build portability but not equivalent to real hardware.
- Endianness and IBM bit numbering are manually encoded in vector and matrix loops, making off-by-one shifts and half-selection mistakes high-risk.
- Some matrix helper branches leave `result[j]` assigned only for recognized instruction masks, and comments note uninitialized-use concerns if unexpected masks reach those paths.
- Floating helpers intentionally do not track all FPSCR exception bits, so they approximate arithmetic results without full architectural exception-state fidelity.
- Guest-state layout and initialization are tightly coupled to `VexGuestPPC32State` and `VexGuestPPC64State` field names, offsets, and vector/ACC sizing.

## Test and Build Signals

Build coverage should include PPC32, PPC64 big-endian, PPC64 little-endian, and non-PPC host builds to exercise assembly and fallback paths. Link checks should ensure every declaration in `guest_ppc_defs.h` resolves. Runtime tests should cover CR/XER round trips, guest-state initialization defaults, precise-memory-exception decisions for R1/LR/R2/CIA ranges, timebase and SPR helper behavior, vector load-shift endianness, BCD/decimal helpers, bfloat/half/float conversions, vector evaluate and permutation helpers, VSX PCV modes for each element size, integer and floating VSX matrix GER variants, `darn`, and copy/paste/abort status handling.
