# Research: sources/valgrind/coregrind/m_dispatch/dispatch-amd64-freebsd.S

## Purpose
This file is the amd64 FreeBSD version of Valgrind's translation dispatcher. It saves host state, jumps into the code cache, services continuation exits, performs fast indirect-branch lookups, and returns two machine words of dispatch status to C.

## Important APIs/Data Structures
- Entry label: `VG_(disp_run_translations)`.
- Continuation labels: `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Uses amd64 guest RIP offset `OFFSET_amd64_RIP`.
- Uses `VG_(tt_fast)` four-way fast cache with `FCS_g0..FCS_g3` and `FCS_h0..FCS_h3`.
- Updates `VG_(stats__n_xIndirs_32)`, hit counters, and miss counter.

## Control Flow
The function receives `two_words` in `%rdi`, guest state in `%rsi`, and starting host address in `%rdx`. It pushes caller-visible registers, initializes x87 and SSE control state, clears DF, puts guest state in `%rbp`, and jumps into translated code. Continuation points set trace codes and optional patch addresses before jumping to `postamble`. The indirect continuation reads guest RIP, computes the fast-cache set, probes four ways, promotes way 1-3 hits upward, and jumps directly to the cached translation; a miss returns `VG_TRC_INNER_FASTMISS`.

## Dependencies
- Includes `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, `pub_core_transtab_asm.h`, and `libvex_guest_offsets.h`.
- Enabled under `VGP_amd64_freebsd`.
- Uses ELF `.type`/`.size` metadata and `MARK_STACK_NO_EXEC`.

## Integration Points
- C dispatcher code calls `VG_(disp_run_translations)` and consumes the two-word result written by the postamble.
- Generated translations and chaining code call the exported continuation labels.
- Translation-table C code must maintain `VG_(tt_fast)` in the layout assumed by this assembly.

## Risks
- ABI preservation errors can corrupt FreeBSD host state after returning from generated code.
- Chaining return-address subtraction must stay synchronized with generated amd64 call-stub sizes.
- Fast-cache hash and offsets must match C definitions exactly.
- FPU and MXCSR checks are sensitive to generated code changing host control state.

## Test/Build Signals
- Build signal: FreeBSD amd64 assembly compiles and links with all continuation labels.
- Tests should exercise direct entry, slow/fast chain exits, indirect-branch cache hits in each way, fast misses, assisted exits, event-counter exits, and invariant failure.
- Counter changes in `stats__n_xIndirs_32` and hit/miss counters are useful runtime signals for the indirect path.
