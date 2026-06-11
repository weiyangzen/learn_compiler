# Research: sources/mold/third-party/mimalloc/include/mimalloc-stats.h

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/include/mimalloc-stats.h`
Public stats ABI definition. Important pieces are `MI_STAT_VERSION`, `mi_stat_count_t`, `mi_stat_counter_t`, the `MI_STAT_FIELDS()` macro list, `mi_stats_t`, and exported retrieval APIs `mi_stats_get` / `mi_stats_get_json`. It depends on `mimalloc.h` and `stdint.h`, and integrates as the stable-ish statistics surface for tooling/telemetry. Main risk is ABI evolution: comments mark some fields as version-specific and reserve future slots, so consumers should honor `version` and struct-size arguments.
