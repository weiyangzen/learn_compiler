# Research: sources/mold/third-party/mimalloc/src/random.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/random.c`
Purpose: internal pseudorandom generator and seeding logic, using ChaCha20 to avoid libc/OS RNG costs and locks while preserving security-sensitive unpredictability.

- `MI_CHACHA_ROUNDS` is set to 20; the implementation uses the original 64-bit nonce/counter ChaCha layout.
- Core primitives are `rotl`, `qround`, `chacha_block`, `chacha_next32`, `read32`, `chacha_init`, and `chacha_split`.
- Public/random-facing APIs are `_mi_random_init`, `_mi_random_init_weak`, `_mi_random_reinit_if_weak`, `_mi_random_split`, `_mi_random_next`, and `_mi_os_random_weak`.
- The OS only seeds the generator through `_mi_prim_random_buf`; after initialization, all draws come from the local ChaCha state in `mi_random_ctx_t`.
- Weak fallback seeding mixes ASLR (`&_mi_os_random_weak`), current clock, and `_mi_random_shuffle`; it marks `ctx->weak = true` so callers can later reinitialize with strong randomness.
- Integration role: supplies per-heap/page secret keys and randomized behaviors used elsewhere, including secure free-list shuffling and pointer/cookie hardening.
- Dependencies are modest: primitive randomness/time hooks plus `_mi_memcpy`/`memset`.
- Risk: on backends without secure randomness support, allocator security features degrade to time/ASLR-derived entropy until reinitialized.
- Study note: `chacha_split` is important because it derives new contexts by changing nonce only, keeping stream separation explicit and cheap.
