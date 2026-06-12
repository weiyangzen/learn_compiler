# Research: sources/valgrind/coregrind/m_dispatch/dispatch-arm-linux.S

## Purpose
This file implements Valgrind's ARM Linux dispatcher. It sets up the ARM host state expected by generated code, enters translated code, handles continuation exits, performs inline fast translation-cache lookup for indirect branches, and writes the dispatch result back to C.

## Important APIs/Data Structures
- Entry: `VG_(disp_run_translations)`.
- Continuations: `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Guest-state pointer convention: `r8` holds guest state while translated code runs.
- Return convention before postamble: `r1` holds the trace code and `r2` holds the optional second word.
- Uses `OFFSET_arm_R15T` for guest PC and `VG_(tt_fast)` for four-way fast-cache lookup.

## Control Flow
The entry receives `two_words` in `r0`, guest state in `r1`, and host address in `r2`. It saves an even register set for stack alignment, clears FPSCR to the VEX-required default, moves guest state to `r8`, and branches to translated code. The postamble masks FPSCR status bits and returns `VG_TRC_INVARIANT_FAILED` on unexpected control-state changes, restores registers, stores `r1/r2` to `two_words`, and returns. Chain continuations use `lr` to compute the patch address by subtracting the generated call sequence length. The indirect path reads guest `R15T`, hashes to a fast-cache set, probes four ways, promotes hits, updates counters, and branches to cached host code or exits with `VG_TRC_INNER_FASTMISS`.

## Dependencies
- Includes asm basics, dispatch constants, translation-table layout, and ARM guest offsets.
- Compiled under `VGP_arm_linux`.
- Uses ARM instructions such as `fmxr/fmrx`, `movw/movt`, `ubfx`, and `bx`.

## Integration Points
- Core dispatch C code calls this entry for ARM Linux translated execution.
- VEX-generated ARM code depends on `r8` as the guest-state base and on the exported continuation labels.
- Fast-cache offsets and stats symbols are shared with translation-table management code.

## Risks
- Stack alignment and saved-register list must remain ABI-correct.
- The duplicate branch-looking code in the way-0 probe must still assemble to intended control flow; changes should be reviewed at instruction level.
- Chain patch offset constants must match the generated `movw/movt/blx` sequence.
- FPSCR invariant masking must allow status flags while rejecting control-mode corruption.

## Test/Build Signals
- Build signal: successful ARM Linux assembly with all continuation labels and no executable stack.
- Runtime tests should cover entry/exit, FPSCR invariant handling, slow/fast chaining, four-way indirect cache hits, fast misses, event-counter exits, and assisted exits.
- Stats counters for indirect hits and misses give path coverage signals.
