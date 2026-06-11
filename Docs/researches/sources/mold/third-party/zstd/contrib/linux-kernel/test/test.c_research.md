# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/test.c

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/test.c`
- Purpose: self-test for the Linux-kernel zstd wrapper API, exercising compression, decompression, streaming, workspace sizing, level bounds, and stack usage expectations.
- Important symbols/deps: `CONTROL()` abort-based assertion macro; `test_btrfs()` validates stream APIs and `windowLog <= 17`; `test_decompress_unzstd()` covers one-shot `cctx`/`dctx`; `test_stack_usage()` probes stack footprint via `set_stack()` / `fill_stack()` / `check_stack()`. Depends entirely on `<linux/zstd.h>`.
- Risks/study notes: `g_stack` points at an expired stack array after `set_stack()`, so the stack probe is intentionally non-portable/UB-ish and only meaningful in this test environment. The test also hardcodes kernel-facing expectations like max clevel `22` and stack budget `<= 2560`, so ABI changes in upstream zstd wrappers can break it.
