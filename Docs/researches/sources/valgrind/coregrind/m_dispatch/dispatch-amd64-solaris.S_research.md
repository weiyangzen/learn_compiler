# Research: sources/valgrind/coregrind/m_dispatch/dispatch-amd64-solaris.S

## Purpose
This file provides the Solaris amd64 dispatcher for Valgrind's translated-code execution. It is the platform-specific assembly bridge that saves host registers, enters VEX-generated code, handles code-cache exits, performs indirect fast-cache lookup, and returns dispatch status to C.

## Important APIs/Data Structures
- `VG_(disp_run_translations)` is the exported entry point.
- Exported continuation points are the slow/fast chain stubs, indirect jump continuation, assisted exit, and event-check failure exit.
- Uses `OFFSET_amd64_RIP` from generated VEX guest offsets.
- Uses `VG_(tt_fast)` with fast-cache-set offsets and indirect-branch stats counters.

## Control Flow
The dispatcher receives the result buffer, guest state, and initial host address in the normal amd64 calling registers. It saves integer registers, sets x87 and SSE control state to VEX defaults, clears DF, assigns `%rbp` as guest-state pointer, and jumps to translated code. Continuations return to `postamble` with trace codes and optional second words. Indirect exits hash guest RIP into `VG_(tt_fast)`, probe and promote four cache ways, and jump to a cached translation or report a fast miss.

## Dependencies
- Includes `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, `pub_core_transtab_asm.h`, and `libvex_guest_offsets.h`.
- Enabled only for `VGP_amd64_solaris`.
- Uses ELF `.type` and `.size`, plus `MARK_STACK_NO_EXEC`.

## Integration Points
- Called by Valgrind core dispatch code for Solaris amd64 targets.
- Continuation labels are referenced by generated code and chaining mechanisms.
- Depends on common translation-table layout shared with other amd64 dispatchers.

## Risks
- Solaris ABI and assembler syntax must match the save/restore sequence and exported symbols.
- Patch address calculation relies on fixed generated-call instruction sizes.
- Any mismatch in guest RIP offset or fast-cache layout breaks indirect dispatch.
- Control-word invariant checks expose generated code that fails to restore host FP/SIMD state.

## Test/Build Signals
- Build signal: assembly and link success under `VGP_amd64_solaris`.
- Runtime validation should cover normal code-cache entry, slow/fast chain exits, indirect branch hit/miss paths, assisted exits, and counter-zero exits.
- Solaris-specific CI should verify no executable-stack requirement and correct symbol visibility.
