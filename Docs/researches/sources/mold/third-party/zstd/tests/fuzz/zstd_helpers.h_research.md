# Research: sources/mold/third-party/zstd/tests/fuzz/zstd_helpers.h

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/zstd_helpers.h`
- Purpose: shared declarations for fuzz helper utilities and fuzz dictionary type.
- Important symbols:
  - Declares `kMinClevel`, `kMaxClevel`.
  - Declares `FUZZ_setRandomParameters()`, random parameter builders, and `FUZZ_train()`.
  - Defines `FUZZ_dict_t { void* buff; size_t size; }`.
  - Conditionally exposes `extern void* FUZZ_seqProdState;` under `FUZZ_THIRD_PARTY_SEQ_PROD`.
- Dependencies: `zstd.h`, `zstd_errors.h`, `fuzz_data_producer.h`, C linkage guards for C++.
- Integration role: API boundary between fuzz targets and `zstd_helpers.c`; also centralizes access to static-linking-only Zstd declarations via `#define ZSTD_STATIC_LINKING_ONLY`.
- Risks:
  - Consumers inherit reliance on static-linking-only internals and compile-time feature flags.
- Study notes: small but important for understanding how the fuzz suite shares parameter generation and optional third-party sequence producer state.
