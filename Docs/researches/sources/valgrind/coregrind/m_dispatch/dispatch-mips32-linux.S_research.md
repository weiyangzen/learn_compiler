# Research: sources/valgrind/coregrind/m_dispatch/dispatch-mips32-linux.S

## Purpose
This file implements Valgrind's MIPS32 Linux translated-code dispatcher. It saves MIPS host state, enters generated code, handles continuation exits, does inline fast translation-cache lookup for indirect branches, and returns dispatch status through a two-word result buffer.

## Important APIs/Data Structures
- Entry: `VG_(disp_run_translations)`.
- Continuations: `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- Guest-state pointer convention: `$23` holds guest state.
- Return convention before postamble: `$2` contains the trace code and `$3` contains the optional second word.
- Uses `OFFSET_mips32_PC`, `VG_(tt_fast)`, fast-cache offsets, and indirect stats counters.

## Control Flow
The entry receives `two_words` in `$4`, guest state in `$5`, and host address in `$6`. It creates a 64-byte aligned stack frame, saves return address, callee-saved registers, `gp`, `fp/s8`, and the result-buffer pointer, moves guest state into `$23`, and jumps to host code. The postamble restores the result pointer, writes `$2/$3`, restores saved registers, tears down the frame, and returns. Chain continuations use `$31` to compute the patch site by subtracting the generated load/call/nop sequence length. The indirect continuation reads guest PC, hashes it, probes four fast-cache ways, promotes hits, jumps to cached host code, or returns `VG_TRC_INNER_FASTMISS`.

## Dependencies
- Includes `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, `pub_core_transtab_asm.h`, and `libvex_guest_offsets.h`.
- Compiled under `VGP_mips32_linux`.
- Depends on MIPS32 delay-slot and calling-convention behavior, including explicit `nop`/padding after jumps.

## Integration Points
- Called by Valgrind dispatch C code on MIPS32 Linux.
- Generated MIPS code uses `$23` as guest-state base and calls or branches to continuation labels.
- Fast translation-cache layout and stats symbols are shared with C code.

## Risks
- Delay slots and branch/jump padding are easy to break during edits.
- Patch-site subtraction must match the exact generated `mkLoadImm_EXACTLY2or5`, `jalr`, and `nop` sequence.
- No FP control invariant check appears in this file, so host FP state assumptions are handled elsewhere or by generated-code convention.
- Direct global loads/stores for stats and cache tables are sensitive to assembler/linker relocation behavior.

## Test/Build Signals
- Build signal: MIPS32 Linux assembly compiles and exports all dispatcher labels.
- Runtime tests should exercise stack-frame restoration, slow/fast chain exits, indirect hits in each cache way, fast miss exits, assisted exits, and event-counter exits.
- Instruction-level tests or disassembly review should verify delay slots and patch-site offsets.
