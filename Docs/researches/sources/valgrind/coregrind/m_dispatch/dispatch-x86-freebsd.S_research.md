# Research: sources/valgrind/coregrind/m_dispatch/dispatch-x86-freebsd.S

## Purpose

This file implements the 32-bit x86 FreeBSD Valgrind dispatch loop. It performs the same core entry and postamble duties as the other x86 dispatchers, but its indirect-branch continuation uses a simpler one-entry-per-hash fast-cache lookup in this source.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` is an i386 stack-argument pseudo-function.
- `%ebp` holds the generated-code guest-state pointer.
- `%eax` and `%edx` hold result words before storage in `two_words`.
- Continuation labels are `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- `VG_(tt_fast)` is indexed as pairs of 32-bit guest/host words using `VG_TT_FAST_MASK`.

## Control Flow

Entry saves general registers, initializes x87 control word to `0x027F`, optionally initializes MXCSR to `0x1F80`, clears DF, sets `%ebp = guest_state`, and jumps to `host_addr`. The postamble validates x87/MXCSR state, converts violations to `VG_TRC_INVARIANT_FAILED`, stores `%eax/%edx` into the caller's result buffer, restores registers, and returns.

Chain continuations pop the return address into `%edx`, subtract seven bytes to identify the patch site, set the appropriate chain TRC in `%eax`, and branch to the postamble. The `xindir` path reads `OFFSET_x86_EIP(%ebp)`, increments `VG_(stats__n_xIndirs_32)`, masks the guest address into an index, compares a single cached guest value, and jumps to the cached host address on hit. On mismatch it increments miss stats and returns `VG_TRC_INNER_FASTMISS`.

## Dependencies

- `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, and `pub_core_transtab_asm.h`.
- `libvex_guest_offsets.h` for `OFFSET_x86_EIP`.
- `VG_(machine_x86_have_mxcsr)` controls SSE setup and validation.
- Compilation is gated by `VGP_x86_freebsd`.

## Integration Points

The dispatcher is the FreeBSD x86 ABI boundary from coregrind into generated code. The generated-code contract uses `%ebp` for guest state and calls the exported continuation labels. The fast-cache layout expected here is the older/simple guest-host pair form, so it must match the translation table definitions used for this target.

## Risks

The simpler fast lookup differs from the four-way cache used in the Linux/Darwin/Solaris x86 files, which is a porting and maintenance risk if shared translation-cache definitions change. Chain patch arithmetic is tied to a seven-byte call sequence. FPU/MXCSR invariant failures indicate translated code or helper paths leaked host control state.

## Test/Build Signals

Build signals include successful i386 FreeBSD assembly and symbol relocation for direct `VG_(tt_fast)(,%ebx,8)` addressing. Runtime signals include stable FPU/MXCSR checks, correct fast-cache hits/misses, valid chain patching, and `VG_TRC_INNER_COUNTERZERO` returns when event checks fail.
