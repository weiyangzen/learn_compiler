# Research: sources/mold/third-party/tbb/include/oneapi/tbb/blocked_rangeNd.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_rangeNd.h`
- Purpose: preview-era N-dimensional range API retained behind `TBB_PREVIEW_BLOCKED_RANGE_ND`.
- Important symbols/configuration: hard `#error` unless preview macro is enabled; alias `blocked_rangeNd = blocked_rangeNd_impl<Value, N>`; `ndims()`, `dim()`, split constructors.
- Dependencies: same conceptual stack as `blocked_nd_range.h` but older naming and less polished public surface.
- Integration role: backward-compatibility or experimental path for code using the older `blocked_rangeNd` spelling.
- Risks: preview-only header means unstable API expectation; lacks the newer C-array constructor and richer deduction guides present in `blocked_nd_range.h`.
- Study notes: implementation is structurally almost the same as `blocked_nd_range_impl`, making it mainly a legacy compatibility layer.
