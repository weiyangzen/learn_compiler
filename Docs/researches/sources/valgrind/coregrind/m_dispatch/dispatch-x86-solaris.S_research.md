# Research: sources/valgrind/coregrind/m_dispatch/dispatch-x86-solaris.S

## Purpose

This file implements the 32-bit x86 Solaris dispatch loop for Valgrind. It mirrors the main x86 multi-way fast-cache dispatcher while using the Solaris target guard and ELF-style symbol metadata.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` is the exported dispatch entry.
- `%ebp` is the guest-state pointer used by generated translations.
- `%eax/%edx` are the staged return words.
- Continuation labels cover slow chain, fast chain, indirect exit, assisted exit, and event-counter exit.
- `VG_(tt_fast)` is a four-way fast cache with `FCS_g*` and `FCS_h*` fields.

## Control Flow

Entry saves all integer registers, sets x87 control word to `0x027F`, sets MXCSR to `0x1F80` when available, clears DF, loads `%ebp` from the `guest_state` argument, and jumps to `host_addr`. The postamble checks x87 and MXCSR invariants, converts a violation into `VG_TRC_INVARIANT_FAILED`, stores return words to `two_words`, restores registers, and returns.

Chain continuations pop the return address and subtract the fixed seven-byte chain-call sequence before returning the appropriate chain TRC. The indirect continuation reads `OFFSET_x86_EIP(%ebp)`, increments the xindir counter, hashes into `VG_(tt_fast)`, checks four ways, promotes hits upward, jumps to the cached host address on hit, and returns `VG_TRC_INNER_FASTMISS` on miss. Assisted and event-check continuations return `VG_TRC` values without patch addresses.

## Dependencies

- `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, and `pub_core_transtab_asm.h`.
- `libvex_guest_offsets.h` for `OFFSET_x86_EIP`.
- Runtime `VG_(machine_x86_have_mxcsr)` capability flag.
- Compilation is gated by `VGP_x86_solaris`.

## Integration Points

The file integrates Solaris x86 builds with the common dispatch contract: result buffer, guest-state register, continuation labels, and translation-cache fast lookup. Generated code and the C dispatcher must agree on the chain-call sequence length and on `FastCacheSet` field offsets.

## Risks

Most risks are inherited from the x86 dispatcher pattern: chain patch offsets can become stale, FPU/MXCSR invariant checks can expose generated-code state leaks, and the assembly cache lookup must match C layout. Solaris-specific assembler/linker behavior should be checked for `.type`, `.size`, and symbol relocation forms.

## Test/Build Signals

Build signals include successful Solaris i386 assembly under `VGP_x86_solaris` and correct relocation of `VG_(tt_fast)` and stats globals. Runtime signals include normal translated execution without invariant failures, correct xindir hit/miss accounting, and successful slow/fast chain patching.
