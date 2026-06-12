# Research: sources/valgrind/coregrind/m_dispatch/dispatch-arm64-linux.S

## Purpose
This file implements the AArch64 Linux dispatch loop for Valgrind translated code. It bridges C into generated code, preserves host registers, maintains VEX-required FP/SIMD state, services continuation exits, and performs inline fast translation-cache lookups for indirect branches.

## Important APIs/Data Structures
- Entry label: `VG_(disp_run_translations)`.
- Continuation labels: `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Uses ARM64 guest PC offset from `libvex_guest_offsets.h`.
- Uses `VG_(tt_fast)`, `FCS_g*`, `FCS_h*`, `VG_TT_FAST_*`, and indirect stats counters.

## Control Flow
The dispatcher saves registers and the result pointer, sets FP/SIMD control state, stores guest-state state for generated code, then branches to the initial host translation. Chain continuations compute patch locations from link-register state and return slow/fast chain trace codes. The indirect continuation reads guest PC, hashes it into the fast translation cache, probes four ways, moves hits toward the front, and branches to the cached host address. Miss, assisted, and event-check continuations branch to `postamble`, which checks invariants, stores the two result words, restores registers, and returns.

## Dependencies
- Includes Valgrind asm basics, dispatch constants, translation-table layout, and VEX guest offsets.
- Compiled under `VGP_arm64_linux`.
- Uses AArch64-specific instruction sequences for address materialization, branching, and register save/restore.

## Integration Points
- Main execution entry for Valgrind on arm64 Linux.
- Generated translations rely on the dispatcher's guest-state register convention and exported continuation labels.
- Translation-table management code relies on this assembly using the same fast-cache hash and set layout.

## Risks
- Instruction-size assumptions in chain continuation comments must match generated stubs exactly.
- Register-save layout must preserve ABI state while allowing generated code to use its expected registers.
- Fast-cache direct jumps bypass C validation, so stale or corrupted entries have immediate control-flow impact.
- FP/SIMD invariant checks are sensitive to both generated-code correctness and platform ABI details.

## Test/Build Signals
- Build signal: arm64 Linux assembly compiles, links, and marks stack non-executable.
- Runtime signals include correct two-word returns, chain-me behavior, indirect branch hit/miss coverage, event-counter exits, assisted exits, and invariant failures when FP/SIMD control state is intentionally perturbed.
- Indirect-branch stats counters should reflect path-specific tests.
