# Research: sources/valgrind/coregrind/m_dispatch/dispatch-amd64-linux.S

## Purpose
This is the amd64 Linux dispatch loop for Valgrind translated code. It bridges C and VEX-generated machine code, maintains required host control state, implements code-cache continuation exits, and performs inline fast translation-cache lookup for indirect branches.

## Important APIs/Data Structures
- Entry: `VG_(disp_run_translations)(UWord *two_words, void *guest_state, Addr host_addr)`.
- Continuations: `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Guest state register convention: `%rbp` holds the guest-state pointer while translated code runs.
- Return convention: `%rax` is the trace code and `%rdx` is the second result until `postamble` writes them to `two_words`.
- Fast-cache state: `VG_(tt_fast)` and `FCS_*` offsets.

## Control Flow
The preamble saves all integer registers with `%rdi` saved last, resets x87 and MXCSR control words, clears DF, moves guest state to `%rbp`, and jumps through `%rdx`. `postamble` validates control-word invariants, converts violations to `VG_TRC_INVARIANT_FAILED`, restores registers, stores two return words through the saved `%rdi`, and returns. Chain continuations pop the generated-call return address, subtract the known stub length, set slow/fast chain trace codes, and exit. `xindir` reads `OFFSET_amd64_RIP(%rbp)`, hashes it, probes the four-way fast cache, promotes nonzero-way hits, and jumps to host code on hit; otherwise it exits with `VG_TRC_INNER_FASTMISS`.

## Dependencies
- Includes asm basics, dispatch constants, translation-table layout, and VEX amd64 guest offsets.
- Gated by `VGP_amd64_linux`.
- Uses ELF metadata and `MARK_STACK_NO_EXEC`.
- Has a conditional `ENABLE_INNER` skip for the x87 invariant check during self-hosting.

## Integration Points
- Primary runtime bridge from scheduler/dispatcher C code into translated code on amd64 Linux.
- Generated code must use the documented continuation labels and leave return values in the expected registers.
- Translation-cache definitions and guest-offset generation must stay aligned with this assembly.

## Risks
- Any mismatch in saved registers, stack alignment, or continuation ABI can destabilize all translated execution.
- The chain patch-site constants depend on exact generated instruction lengths.
- The fast-cache code directly mutates cache ordering and counters without C safety checks.
- FPU/SSE invariant failures may indicate generated-code bugs or missing host-state restoration.

## Test/Build Signals
- Build signal: successful amd64 Linux assembly and linkage with all referenced Valgrind symbols.
- Runtime tests should cover entry/return, chain-me exits, indirect hits in ways 0-3, miss path, event counter zero, assisted TRC return, and invariant violation.
- Performance counters for indirect branches should move consistently with exercised paths.
