# Research: sources/valgrind/coregrind/m_dispatch/dispatch-x86-linux.S

## Purpose

This file is the 32-bit x86 Linux implementation of Valgrind's dispatch loop. It is the core control-transfer shim between coregrind and VEX-generated x86 translations, including host-state setup, return-value marshaling, invariant checks, and fast indirect-branch dispatch.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` is exported as an ELF function.
- `%ebp` is loaded with the guest-state pointer for generated code.
- `%eax` carries the TRC and `%edx` carries the optional patch address or zero.
- The four-way `VG_(tt_fast)` layout uses `FCS_g*` and `FCS_h*` offsets.
- Stats counters track indirect branches, way-specific hits, and misses.

## Control Flow

The preamble saves all integer registers, initializes x87 state with `finit` plus `fldcw 0x027F`, initializes MXCSR to `0x1F80` when available, clears the direction flag, sets `%ebp`, and jumps to the supplied host translation address.

The postamble verifies the x87 control word and MXCSR, except for the x87 check when `ENABLE_INNER` is defined. If an invariant fails it overwrites the result with `VG_TRC_INVARIANT_FAILED`. It then stores `%eax/%edx` into `two_words`, restores saved registers, and returns. Slow/fast chain continuations derive the patch site by popping the generated return address and subtracting seven bytes. `xindir` reads `OFFSET_x86_EIP(%ebp)`, computes the fast-cache set by xor-hashing the guest address, probes four ways, promotes hits in ways 1 through 3, and returns `VG_TRC_INNER_FASTMISS` on miss.

## Dependencies

- `pub_core_basics_asm.h` for common assembly and `MARK_STACK_NO_EXEC`.
- `pub_core_dispatch_asm.h` for dispatch TRC constants.
- `pub_core_transtab_asm.h` for `VG_TT_FAST_*`, `VG_FAST_CACHE_SET_BITS`, and `FCS_*`.
- `libvex_guest_offsets.h` for `OFFSET_x86_EIP`.
- `VG_(machine_x86_have_mxcsr)` from machine capability setup.
- Compilation is gated by `VGP_x86_linux`.

## Integration Points

This is the Linux x86 ABI endpoint used by the scheduler/compiler side when running a translated block. It must match generated-code assumptions about `%ebp`, chain call templates, and fast-cache layout. It also integrates with error/debugging paths indirectly because `VG_TRC_INVARIANT_FAILED`, fast misses, and counter-zero exits drive higher-level dispatcher decisions.

## Risks

The code is highly sensitive to generated instruction sizes for chain patching. x87/MXCSR checks protect against host-state leakage but may create hard-to-debug failures if helper code changes control words. The hand-coded cache probe and way promotion must stay synchronized with the translation table's C representation.

## Test/Build Signals

Build signals include successful i386 Linux assembly, `.type/.size` metadata, and no executable stack. Runtime signals include successful direct code-cache execution, correct four-way indirect-branch stats, correct chain patch locations, and absence of invariant-failure TRCs in normal generated code.
