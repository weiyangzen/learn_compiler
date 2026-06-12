# Research: sources/valgrind/coregrind/m_dispatch/dispatch-nanomips-linux.S

## Purpose

This file provides the nanoMIPS/Linux implementation of Valgrind's inner dispatch entry point, `VG_(disp_run_translations)`. It bridges C coregrind code into VEX-generated translated code, preserves the host ABI state needed by the caller, and exposes continuation labels used by generated code when chaining, indirect-branch lookup, assisted exits, or event checks require returning to C.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` is the exported entry. It receives the result buffer in `$a0`, the guest state in `$a1`, and the code-cache host address in `$a2`.
- Continuation symbols include `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Return words are carried in `$t4` and `$t5` until the postamble stores them into `two_words[0]` and `two_words[1]`.
- The guest-state pointer is held in `$s7`; indirect branch lookup reads `OFFSET_mips32_PC($s7)`.
- Translation-cache fast lookup uses `VG_(tt_fast)`, `VG_TT_FAST_MASK`, and stats counters such as `VG_(stats__n_xIndirs_32)`.

## Control Flow

The preamble saves `$s0` through `$s7`, `$fp`, `$ra`, `$gp`, and the caller's `two_words` pointer, then moves `guest_state` into `$s7` and jumps directly to `host_addr` with `jrc $a2`. Generated code runs until it transfers control to one of the exported continuation points.

The chain-me continuations place `VG_TRC_CHAIN_ME_TO_SLOW_EP` or `VG_TRC_CHAIN_ME_TO_FAST_EP` in `$t4`, compute the patch site from `$ra - 12`, and branch to `postamble`. The `xindir` continuation reads the guest PC, increments the indirect-branch counter, hashes into `VG_(tt_fast)`, compares the stored guest address, and jumps to the cached host target on hit. On miss it returns `VG_TRC_INNER_FASTMISS`. `xassisted` returns the TRC value that generated code placed in the guest-state pointer register, and `evcheck_fail` returns `VG_TRC_INNER_COUNTERZERO`.

## Dependencies

- `pub_core_basics_asm.h` supplies assembly portability macros and `MARK_STACK_NO_EXEC`.
- `pub_core_dispatch_asm.h` supplies `VG_TRC_*` constants.
- `pub_core_transtab_asm.h` supplies translation-table constants such as `VG_TT_FAST_MASK`.
- `libvex_guest_offsets.h` supplies `OFFSET_mips32_PC`.
- The body is compiled only under `VGP_nanomips_linux`.

## Integration Points

The C dispatcher expects `two_words[0]` to receive a translation-result code and `two_words[1]` to receive either zero or a patch address for chain-me exits. Generated nanoMIPS translations must agree with this file's register convention, especially `$s7` as guest-state pointer and the return-value convention through `$t4/$t5`. The translation-table layout must also match the hand-coded two-word lookup from `VG_(tt_fast)`.

## Risks

Patch-address calculation is instruction-sequence dependent: the chain continuations assume the generated call sequence is 12 bytes. Any change in the nanoMIPS chain-call template must update this subtraction. The fast cache lookup is hand-coded and only compares the first 32-bit guest word because the file assumes little-endian layout. Counter updates are non-atomic, so they are suitable for stats but not synchronization.

## Test/Build Signals

Build coverage requires a `VGP_nanomips_linux` target and successful assembly of nanoMIPS instructions such as `save`, `restore`, `jrc`, and `bc`. Runtime signals include successful direct entry into translated code, correct chain patching after slow/fast chain exits, increasing indirect-branch stats, and no executable-stack requirement because `MARK_STACK_NO_EXEC` is emitted.
