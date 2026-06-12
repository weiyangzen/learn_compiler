# Research: sources/valgrind/coregrind/m_dispatch/dispatch-mips64-linux.S

## Purpose
This file implements the MIPS64 Linux dispatcher for Valgrind translated code. It preserves host registers, enters generated code, handles continuation exits, performs fast indirect-branch translation-cache lookup, and writes a two-word trace result back to C.

## Important APIs/Data Structures
- Entry point: `VG_(disp_run_translations)`.
- Continuation labels: `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Guest-state pointer convention: `$23`.
- Return convention before postamble: `$2` is the TRC and `$3` is the optional second word.
- Uses `OFFSET_mips_PC`, `VG_(tt_fast)`, `FCS_g*`, `FCS_h*`, fast-cache hash constants, and indirect stats counters.

## Control Flow
The entry creates a stack frame, saves return address, callee-saved registers, `gp`, `fp/s8`, and the result-buffer pointer, then moves guest state into `$23` and jumps to the initial host translation. The postamble writes `$2/$3` to the saved result buffer, restores registers, and returns. Slow and fast chain continuations compute the patch address from `$31` by subtracting the generated call sequence size and return the corresponding chain trace code. The indirect continuation reads the guest PC, hashes it to a fast-cache set, probes four ways with promotion on hits, and jumps directly to cached host code. A miss returns `VG_TRC_INNER_FASTMISS`; assisted and event-check exits return their respective trace codes.

## Dependencies
- Includes Valgrind asm basics, dispatch constants, translation-table layout, and MIPS guest offsets.
- Compiled only under `VGP_mips64_linux`.
- Relies on MIPS64 assembler relocation support and branch delay-slot rules.

## Integration Points
- Main translated-code entry for MIPS64 Linux.
- Generated code depends on `$23` as guest-state pointer and on the exported continuation labels.
- Translation-table C code must maintain cache sets and stats counters in the expected layout.

## Risks
- MIPS64 address width and relocation behavior make cache/table address loads sensitive to assembler changes.
- Delay slots, padding words, and patch-site constants must remain synchronized with generated code.
- Register save/restore must preserve the MIPS64 ABI while allowing generated code to clobber dispatcher scratch registers.
- Fast-cache mutation directly controls subsequent translated-code jumps.

## Test/Build Signals
- Build signal: MIPS64 Linux assembly compiles, links, and exports continuation labels.
- Runtime tests should cover normal entry/return, chain-me slow/fast patch requests, indirect hit promotion for ways 1-3, way-0 hits, misses, assisted exits, and event-counter exits.
- Disassembly checks should confirm delay-slot placement and patch-address arithmetic.
