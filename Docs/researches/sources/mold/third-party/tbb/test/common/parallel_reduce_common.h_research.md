# Research: sources/mold/third-party/tbb/test/common/parallel_reduce_common.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/parallel_reduce_common.h`
Thin invocation adapters for `parallel_reduce` and `parallel_deterministic_reduce`. It normalizes overload differences between body-based APIs and functional APIs, and adds `utils_default_partitioner` as a tag meaning “call the overload with no explicit partitioner.” Dependencies are straightforward TBB headers and test utilities; the key integration role is reducing duplication in conformance suites, with low inherent risk beyond minor naming inconsistency (`partiotioner` typo).
