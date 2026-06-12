# Research: sources/valgrind/coregrind/m_dispatch/dispatch-riscv64-linux.S

## Purpose

This file provides the RISC-V 64-bit Linux dispatch loop for Valgrind. It saves callee-saved state, adjusts the guest-state base used by generated code, jumps into the code cache, and implements continuation points for chaining, indirect branches, assisted exits, and event-check exits.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` is exported with arguments in `a0`, `a1`, and `a2`.
- The generated-code guest-state base is stored in `s0` as `guest_state + 2048`; guest offsets are then addressed relative to that biased base.
- Dispatch return words use `t0` and `t1`.
- `VG_(tt_fast)` is a four-way fast translation cache accessed through `FCS_g0/h0` through `FCS_g3/h3`.
- `VG_(stats__n_xIndirs_32)`, `VG_(stats__n_xIndir_hits*_32)`, and `VG_(stats__n_xIndir_misses_32)` collect indirect-branch statistics.

## Control Flow

The preamble allocates a 112-byte aligned frame, saves `ra`, `s0` through `s11`, and the `two_words` pointer, then sets `s0 = guest_state + 2048` and jumps to `host_addr`. The postamble restores saved registers, releases the frame, stores `t0/t1` into `two_words`, and returns.

Chain continuations set the slow or fast chain TRC in `t0`, copy `ra` into `t1`, subtract the fixed 20-byte generated call sequence, and jump to the postamble. `xindir` loads the guest PC from `OFFSET_riscv64_pc-2048(s0)`, hashes it using the `VG_TT_FAST_HASH` shape, probes four fast-cache ways, promotes hits in ways 1 through 3, and jumps directly to the cached host address. Misses return `VG_TRC_INNER_FASTMISS`; assisted and counter-zero continuations return their TRCs without a patch address.

## Dependencies

- `pub_core_basics_asm.h` for assembly platform macros.
- `pub_core_dispatch_asm.h` for TRC constants.
- `pub_core_transtab_asm.h` for cache-set layout and hash constants.
- `libvex_guest_offsets.h` for `OFFSET_riscv64_pc`.
- Compilation is gated by `VGP_riscv64_linux`.

## Integration Points

Generated RISC-V translations must honor the biased guest-state base in `s0`, the fixed chain-call instruction template, and the continuation label ABI. The C side reads `two_words` after return, while the translation-table subsystem supplies the cache array and field offsets used by the hand-coded lookup.

## Risks

The `guest_state + 2048` convention makes all generated-code offsets sensitive to matching VEX layout assumptions. Chain patch arithmetic depends on compressed-instruction sizes in the generated sequence. The assembly uses pseudo-instruction forms for storing globals with scratch registers, so assembler compatibility matters. The fast-cache move-up logic mutates shared cache state without synchronization and is appropriate only under the dispatcher's threading assumptions.

## Test/Build Signals

Build signals include successful RISC-V assembly with compressed-instruction-aware offsets and correct symbol relocation for `VG_(tt_fast)` and stats globals. Runtime signals include correct code-cache entry, fast indirect branches on cache hits, `VG_TRC_INNER_FASTMISS` on misses, and valid chain patch addresses.
