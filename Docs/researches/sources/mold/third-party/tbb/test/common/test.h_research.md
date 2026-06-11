# Research: sources/mold/third-party/tbb/test/common/test.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/test.h`
Minimal doctest integration header for the whole test harness. It selects `DOCTEST_CONFIG_IMPLEMENT_WITH_MAIN` unless already implementing doctest elsewhere, maps `TBB_USE_EXCEPTIONS` to doctest exception configuration, and defines `CHECK_FAST` / `CHECK_FAST_MESSAGE` wrappers. This is foundational infrastructure: any file using doctest macros or `TBB_TEST_THROW` depends on it.
