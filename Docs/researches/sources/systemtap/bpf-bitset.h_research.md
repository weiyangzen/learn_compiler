# Research: sources/systemtap/bpf-bitset.h

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/bpf-bitset.h`
- Declares a compact runtime-sized bitset library tailored for optimizer use, including mutable bit proxies and a 2-D bit matrix.
- Important symbols:
  - `word_t`, `bits_per_word`, `round_words`.
  - `bit_ref` bit proxy with in-place logical operators.
  - `set1_const_ref`, `set1_ref`, `set1` for 1-D bitsets.
  - `set2` for row-indexed 2-D storage.
  - Stream output overload for `set1_const_ref`.
- Dependencies: standard C/C++ headers only.
- Integration role: shared utility header for BPF analysis/allocation code; `set2` is especially important for interference matrices and per-block dataflow sets.
- Risks:
  - Range violations throw exceptions, so callers in low-level optimizer code must stay size-consistent.
  - `set1_ref(size_t *d, size_t w)` uses `size_t*` rather than `word_t*`; equivalent here because `word_t` is `size_t`, but the coupling is implicit.
  - `size()` reports capacity rounded to machine words, not the exact originally requested bit count.
- Study notes: `bit_ref` makes expressions like `cross_call[r1] |= ...` possible; that idiom is used heavily in the allocator.
