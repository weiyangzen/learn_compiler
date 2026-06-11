# Research: sources/mold/third-party/tbb/test/common/config.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/config.h`
- Purpose: central test-build configuration header that enables preview features and normalizes compiler/platform capability macros for the TBB test suite.
- Important symbols: preview feature defines under `__TBB_CPF_BUILD`, `__TBB_CPP14_GENERIC_LAMBDAS_PRESENT`, `__TBB_GCC_WARNING_IGNORED_ATTRIBUTES_PRESENT`, `MAX_TUPLE_TEST_SIZE`, `MByte`, and `__TBB_TEST_SKIP_AFFINITY`.
- Dependencies/integration: includes `oneapi/tbb/detail/_config.h` and, on FreeBSD, `<sys/param.h>`; nearly every test helper includes this to align feature toggles with the library build.
- Risks/study notes: preview macros are only defined if absent, so external build flags can override them. `MAX_TUPLE_TEST_SIZE` is capped to `__TBB_VARIADIC_MAX`, preventing impossible compile-time tuple tests.
