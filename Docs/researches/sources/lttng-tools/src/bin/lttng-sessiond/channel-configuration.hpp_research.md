# Research: sources/lttng-tools/src/bin/lttng-sessiond/channel-configuration.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/channel-configuration.hpp`
- Purpose: defines immutable C++ configuration types for channels shared across sessiond internals.
- Important symbols: `ownership_model_t`; abstract base `channel_configuration` with buffer/full-policy/backend/timer parameters and pure virtual `channel_type()`; concrete `metadata_channel_configuration`; `fmt::formatter` specializations for policy/backend/ownership enums.
- Dependencies: `common/format.hpp`, `vendor/optional.hpp`, STL strings/integer types.
- Integration role: moves channel creation/configuration away from loose C structs into typed, immutable configuration objects used by orchestrators and higher-level config code.
- Risks and study notes: only metadata specialization is visible here; event/data channel specializations likely live elsewhere. Fields are `const`, so mutation requires replacement rather than in-place editing.
