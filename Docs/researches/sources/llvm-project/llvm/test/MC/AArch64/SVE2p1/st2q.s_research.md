# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st2q.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/st2q.s`
Purpose: positive encoding coverage for `st2q`. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; tests two-`q` tuples with register-offset `lsl #4`, base-only, and `mul vl` immediates. Deps/integration: encode/decode and unknown fallback coverage for structured quadword stores. Risks/study: good example of tuple wraparound `{z31.q, z0.q}` being accepted.
