# Research: sources/mold/third-party/zstd/tests/fullbench.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/fullbench.c`
- Purpose: benchmark harness for many zstd compression/decompression entry points, including some internal-only block/literals/sequence operations.
- Key symbols/config: `PrepResult`, many `local_ZSTD_*` wrappers, scenario table `kScenarios`, `benchMem()`, `benchSample()`, `benchFiles()`, and `--zstd=` parameter parsing into `ZSTD_compressionParameters`.
- Dependencies/integration: mixes public API (`zstd.h`) with internal headers/functions (`zstd_internal.h`, `zstd_decompress_internal.h`, `ZSTD_decodeSeqHeaders`, `ZSTD_decodeLiteralsBlock_wrapper`), plus benchmark helpers from `benchfn.h`/`benchzstd.h`.
- Risks/study notes: internal scenarios are compiled only without `ZSTD_DLL_IMPORT`, so this file straddles stable and unstable APIs. Global singleton contexts (`g_zcc`, `g_zdc`, `g_cstream`, `g_dstream`) simplify benchmarking but make state reuse part of measured behavior.
