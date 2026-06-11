# Research: sources/mold/third-party/tbb/test/common/dummy_body.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/dummy_body.h`
Provides minimal synthetic work for timing/concurrency tests. `utils::doDummyWork(std::size_t)` spins on a `volatile` loop to resist optimization, and `utils::DummyBody` exposes both `operator()(int)` and `operator()()` so it can fit different TBB APIs. Dependency surface is tiny (`config.h`, `<cstddef>`); the main risk is that busy-wait duration is platform/compiler dependent, so tests using it are approximate rather than stable performance measurements.
