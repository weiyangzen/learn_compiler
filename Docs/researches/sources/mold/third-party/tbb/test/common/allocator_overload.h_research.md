# Research: sources/mold/third-party/tbb/test/common/allocator_overload.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/test/common/allocator_overload.h`
Purpose: shared test-harness gating for malloc-overload tests. Important macros: `MALLOC_WINDOWS_OVERLOAD_ENABLED` and `HARNESS_SKIP_TEST`, derived from platform, `_MSC_VER`, Win8 UI, and proxy feature macros imported from `proxy.h`. Dependencies: `config.h`, proxy config macros, and TBB config for `__TBB_WIN8UI_SUPPORT`. Integration role: lets tests compile once and skip unsupported allocator-overload environments consistently. Risks/study notes: Windows enablement is deliberately conservative and excludes newer MSVC debug runtimes.
