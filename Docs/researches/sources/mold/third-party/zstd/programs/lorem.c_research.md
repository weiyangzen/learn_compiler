# Research: sources/mold/third-party/zstd/programs/lorem.c

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/lorem.c`
Purpose: synthetic lorem-ipsum text generator for compression/benchmark scenarios. Key symbols/config: `kWords`, weighted length distribution (`kWeights`, `g_distrib`), PRNG `LOREM_rand()`, public entrypoint `LOREM_genBlock()` plus `LOREM_genBuffer()`. Dependencies: `lorem.h`, libc string/assert/limits. Integration: feeds CLI/test tooling that needs compressible text with more text-like structure than purely statistical generators. Risks/study notes: file-level globals (`g_ptr`, `g_nbChars`, `g_randRoot`) make it explicitly non-concurrent; capitalization assumes ASCII; buffer termination is by controlled byte count, not C-string semantics.
