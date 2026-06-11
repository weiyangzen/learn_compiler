# Research: sources/mold/third-party/tbb/include/oneapi/tbb/blocked_nd_range.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_nd_range.h`
- Purpose: public N-dimensional range abstraction for partitioning algorithms, generalizing `blocked_range2d/3d`.
- Important symbols: `blocked_nd_range_impl<Value, N>` storing `std::array<blocked_range<Value>, N>`; `dim_count()`, `dim()`, `empty()`, `is_divisible()`, split constructors, C-array size constructor, optional CTAD guides.
- Dependencies: `blocked_range.h`, `_template_helpers.h`, `_range_common.h`, `_config.h`, `_namespace_injection.h`.
- Integration role: feeds TBB algorithms that consume Range-concept objects while allowing arbitrary dimensionality.
- Risks: split selection uses floating-point normalized-size comparison, so proportionality is approximate; constructor overloads have compiler-version workarounds and CTAD only under preview macros; `N == 0` is rejected by `static_assert`.
- Study notes: split chooses the “largest relative dimension” by comparing `size * other.grainsize`; this is the modern replacement for preview-era `blocked_rangeNd`.
