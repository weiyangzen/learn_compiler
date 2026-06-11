# Research: sources/mold/third-party/blake3/c/blake3_avx2.c

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/c/blake3_avx2.c`
- Purpose and role: AVX2 `hash_many` backend in C intrinsics form, processing eight inputs in parallel and delegating any remainder to SSE4.1 or portable code.
- Important symbols and dependencies: `DEGREE = 8`; helper intrinsics wrappers like `loadu`, `storeu`, `addv`, `xorv`, `rot16/12/8/7`, `transpose_vecs`, `transpose_msg_vecs`, `load_counters`; core workers are `round_fn`, `blake3_hash8_avx2`, and exported `blake3_hash_many_avx2`; depends on `MSG_SCHEDULE`, `IV`, and public constants from `blake3_impl.h`.
- Risks and study notes: counter carry handling in `load_counters` and the transpose logic are the main correctness-sensitive areas; backend only covers the parallel compression path, not the whole hasher API; remainder dispatch means SSE4.1/portable code paths are part of AVX2 integration behavior.
