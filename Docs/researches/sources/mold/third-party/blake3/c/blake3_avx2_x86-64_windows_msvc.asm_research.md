# Research: sources/mold/third-party/blake3/c/blake3_avx2_x86-64_windows_msvc.asm

Source group: `group-007384-3afae4b350af`
Grouped report: `Docs/researches/groups/group-007384-3afae4b350af_research.md`

## `sources/mold/third-party/blake3/c/blake3_avx2_x86-64_windows_msvc.asm`

Purpose: hand-written Windows x64/MSVC AVX2 implementation of `blake3_hash_many_avx2`, optimized for hashing many equal-sized BLAKE3 inputs in parallel. It exports both `blake3_hash_many_avx2` and `_blake3_hash_many_avx2`, matching common MSVC/C symbol naming variants.

Important symbols and configuration:
- `_TEXT` contains one large entry point with a fast 8-way path (`outerloop8`/`innerloop8`) and tail handlers for 4, 2, and 1 remaining inputs (`final7blocks`, `final3blocks`, `final1blocks`).
- `_RDATA` defines SIMD constants: `ADD0`, `ADD1`, `BLAKE3_IV_*`, `BLAKE3_BLOCK_LEN`, `ROT16`, `ROT8`, `CMP_MSB_MASK`, and scalar `BLAKE3_IV`.
- The function preserves Win64 nonvolatile GPRs and XMM6-XMM15, aligns the stack to 64 bytes, and ends with `vzeroupper`, so it is ABI-aware and safe to call from mixed SSE/AVX code.
- Observed Win64 argument layout matches the BLAKE3 “hash many” API shape: register args hold `inputs`, `num_inputs`, `blocks`, `key`; stack args supply `counter`, `increment_counter`, `flags`, `flags_start`, `flags_end`, and `out`.

Dependencies and integration role:
- This file depends on external CPU-feature dispatch and on the exact BLAKE3 flag/counter semantics expected by higher-level code; there are no runtime CPUID checks here.
- The 8-way path broadcasts the key words, loads eight input pointers, transposes eight 64-byte message blocks into lane-major form on the stack, then runs a fully unrolled BLAKE3 compression schedule over AVX2 YMM registers.
- Counter handling is vectorized: `increment_counter` is turned into an all-ones/all-zeros mask, `ADD0`/`ADD1` create per-lane deltas, and `CMP_MSB_MASK` supports carry propagation into the high 32-bit counter words.
- Tail paths reuse the same algorithm at narrower widths, so one entry point covers all remaining input counts without scalar fallback until the final single-input path.

Risks:
- Extremely high maintenance risk: correctness depends on manual register allocation, stack-slot conventions, and long unrolled instruction sequences with no structural abstraction.
- ABI fragility is real: stack offsets such as `[rbp+68H]`, `[rbp+70H]`, and `[rbp+90H]` are tied to Win64 calling convention and the exact prologue layout.
- Portability is intentionally narrow: this is Windows/MSVC syntax and AVX2-specific; any build-system mismatch or missing feature gating would fail hard.
- Review/debug difficulty is high because message permutation, round structure, and output re-transposition are encoded as raw shuffle sequences rather than named helper macros.

Study notes:
- Read it in layers: prologue/argument setup, vectorized counter init, `outerloop8` load+transpose stage, repeated round schedule, output transpose/store, then 4/2/1 tail reductions.
- The most useful landmarks are the saved counter vectors at `[rsp+220H]/[rsp+240H]`, block-byte limit at `[rsp+2C0H]`, per-block flags staged through `[rsp+200H]`, and the final lane-to-output transposes before stores to `out`.
