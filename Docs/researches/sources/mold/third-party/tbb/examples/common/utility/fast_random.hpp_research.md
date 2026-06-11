# Research: sources/mold/third-party/tbb/examples/common/utility/fast_random.hpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/utility/fast_random.hpp`
Small deterministic RNG utility based on a linear congruential update and a static prime table. `FastRandom` exposes `get()` and `get(seed)` and relies on `internal::GetPrime`. It is a demo helper, not a high-quality or secure RNG.
