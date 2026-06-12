# Research: sources/valgrind/coregrind/m_dispatch/dispatch-s390x-linux.S

## Purpose

This file implements the s390x Valgrind dispatch loop. It preserves the s390x ABI state, switches floating-point control to the guest-requested value before running translated code, and returns to coregrind through architecture-specific continuation labels.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` receives its arguments in `%r2`, `%r3`, and `%r4`.
- `%r13` is the generated-code guest-state pointer.
- `%r0` and `%r1` carry the two dispatch return words.
- Stack-frame offsets use `S390_INNERLOOP_FRAME_SIZE`, `S390_OFFSET_SAVED_FPC_V`, and `S390_OFFSET_SAVED_R2`.
- `VG_(tt_fast)` is probed with `FCS_g*`/`FCS_h*`; guest IA comes from `OFFSET_s390x_IA(%r13)`.

## Control Flow

Entry saves ABI-preserved GPRs `%r6` through `%r15`, allocates the inner-loop frame, saves FPRs `%f8` through `%f15`, stores the guest-state pointer in `%r13`, saves `%r2` for the result buffer, saves Valgrind's FPC, loads the guest FPC from the guest state, and branches to the host translation in `%r4`.

The postamble restores Valgrind's FPC, retrieves `two_words`, stores `%r0/%r1`, restores FPRs and GPRs, removes the frame, and returns through the link register. Chain continuations set `%r0` to the slow or fast chain TRC and rely on `%r1` already containing the patch address. `xindir` reads the guest IA, hashes it into the four-way fast cache, promotes hits, jumps to cached host code on hit, and returns `VG_TRC_INNER_FASTMISS` on miss. Assisted and event-check continuations return `VG_TRC` values through `%r0`.

## Dependencies

- `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, and `pub_core_transtab_asm.h`.
- `libvex_guest_offsets.h` for `OFFSET_s390x_IA` and `OFFSET_s390x_fpc`.
- `libvex_s390x_common.h` for s390 register and stack-frame constants.
- Compilation is gated by `VGA_s390x`.

## Integration Points

Generated s390x code must use `%r13` for guest state and must populate `%r1` with the patch address before chain continuations. The dispatcher integrates directly with guest floating-point state by loading guest FPC at entry and restoring Valgrind FPC at exit. The fast-cache lookup must match the core translation table layout.

## Risks

FPC switching is a critical correctness boundary: failure to restore Valgrind's FPC would leak client floating-point settings into the core. Chain continuations differ from several other architectures because they do not derive the patch site from the link register. The four-way cache update is hand-written and must remain consistent with `FastCacheSet`. Stats updates are simple non-atomic increments.

## Test/Build Signals

Build signals include successful s390x assembly with `larl`, `stmg/lmg`, and FPC instructions. Runtime signals include correct guest FPC behavior, successful direct and indirect translation dispatch, accurate chain patching through `%r1`, and no executable-stack requirement through `MARK_STACK_NO_EXEC`.
