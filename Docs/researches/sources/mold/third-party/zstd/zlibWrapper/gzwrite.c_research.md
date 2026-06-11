# Research: sources/mold/third-party/zstd/zlibWrapper/gzwrite.c

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/gzwrite.c`
- Purpose: gz write path built on `deflate`, which the wrapper can redirect to zstd compression.
- Key symbols/deps: `gz_init`, `gz_comp`, `gz_zero`, `gz_write`, and public `gzwrite`, `gzfwrite`, `gzputc`, `gzputs`, `gzprintf`, `gzflush`, `gzsetparams`, `gzclose_w`.
- Integration/risk/study: output semantics still present a gzip/zlib-like API while actual compression may be zstd if wrapper toggles are enabled; portability branches contain some stale-looking legacy code paths (`state.state->error`, `size`) that are likely dead in modern builds but worth scrutinizing before broader platform enablement.
