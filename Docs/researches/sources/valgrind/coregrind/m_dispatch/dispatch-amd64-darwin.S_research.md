# Research: sources/valgrind/coregrind/m_dispatch/dispatch-amd64-darwin.S

## Purpose
This assembly file implements Valgrind's amd64 Darwin dispatcher. It enters translated code from C, preserves host state, normalizes FPU/SSE state for VEX-generated translations, handles exits from the code cache, and performs fast indirect-branch translation-cache lookups.

## Important APIs/Data Structures
- Exported entry: `VG_(disp_run_translations)(UWord *two_words, void *guest_state, Addr host_addr)`.
- Exported continuation points: `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Uses `VG_(tt_fast)` fast translation cache with `FCS_g*` and `FCS_h*` offsets.
- Uses `OFFSET_amd64_RIP` to read the next guest PC from guest state.
- Return codes include `VG_TRC_CHAIN_ME_TO_SLOW_EP`, `VG_TRC_CHAIN_ME_TO_FAST_EP`, `VG_TRC_INNER_FASTMISS`, `VG_TRC_INNER_COUNTERZERO`, and `VG_TRC_INVARIANT_FAILED`.

## Control Flow
The entry saves all integer registers, sets x87 control word to `0x027F`, sets MXCSR to `0x1F80`, clears the direction flag, stores the guest-state pointer in `%rbp`, and jumps to `host_addr`. Translated code eventually jumps or calls a continuation point. Chain continuations compute the patch site from the return address and leave through `postamble`. `xindir` hashes guest RIP, probes four fast-cache ways, promotes hits toward the front, and jumps to the cached host address on hit. Miss, assisted, and event-counter exits place a trace code in `%rax`, an optional second word in `%rdx`, and branch to `postamble`. The postamble checks FPU/SSE invariants, writes two return words, restores saved registers, and returns to C.

## Dependencies
- Includes `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, `pub_core_transtab_asm.h`, and `libvex_guest_offsets.h`.
- Compiled only under `VGP_amd64_darwin`.
- Uses Darwin-compatible global symbol directives and `MARK_STACK_NO_EXEC`.

## Integration Points
- Called by core dispatch C code to run translated basic blocks.
- Continuation labels are embedded in generated code and chaining stubs.
- Fast-cache layout and hash constants must match `pub_core_transtab_asm.h` and C translation-table management.

## Risks
- Patch-site adjustment constants must match the exact generated call sequence; any encoder change can break chaining.
- Register-save order and Darwin ABI details are critical because this is a pseudo-function crossing generated code and C.
- FPU/MXCSR invariant checks can return `VG_TRC_INVARIANT_FAILED` if translated code violates VEX assumptions.
- Fast-cache promotion mutates shared dispatch state and must match cache-set layout exactly.

## Test/Build Signals
- Build signal: assembly succeeds for `VGP_amd64_darwin` and exports the expected labels.
- Runtime signals include correct execution of direct chains, slow/fast chaining patch requests, indirect branch hits/misses, event counter exits, and invariant-failure handling.
- Darwin-specific smoke tests should verify symbol naming/linking and stack executability metadata.
