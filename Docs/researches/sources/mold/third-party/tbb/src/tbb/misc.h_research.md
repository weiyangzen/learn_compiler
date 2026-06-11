# Research: sources/mold/third-party/tbb/src/tbb/misc.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/misc.h`
- Purpose: broad internal utility header for warnings, hardware/page sizing, affinity helpers, random generation, atomics, CPU features, and RTM helpers.
- Important symbols: `AvailableHwConcurrency`, `DefaultSystemPageSize`, `PrintVersion`, `FastRandom`, `atomic_update`, `affinity_helper`, `cpu_features_type`, transaction helpers like `begin_transaction`.
- Dependencies: `_config.h`, `_assert.h`, `_utils.h`, optional `oneapi/tbb/info.h`, OS affinity headers.
- Integration role: common support layer used across scheduler, market, binding, and speculative-locking code.
- Risks: mixes many unrelated facilities; affinity APIs are heavily platform-conditional and may silently noop on unsupported systems.
