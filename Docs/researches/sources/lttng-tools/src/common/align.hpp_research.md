# Research: sources/lttng-tools/src/common/align.hpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/align.hpp`
- Provides low-level alignment macros for ceil/floor alignment and offset-to-alignment calculations.
- Important macros are `lttng_align_ceil`, `lttng_align_floor`, `lttng_offset_align`, and `lttng_offset_align_floor`; they rely on power-of-two alignment and `LTTNG_BUILD_RUNTIME_BUG_ON`.
- Integration role is generic binary-layout support for low-level/common code. Study note: these are ABI-sensitive utilities, so callers must respect the power-of-two precondition to avoid undefined alignment math.
