# Research: sources/perfetto/src/shared_lib/test/BUILD.gn

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/test/BUILD.gn`
Purpose: GN targets for shared-library test utilities, benchmarks, and integration tests.

- Important configuration: `source_set("utils")`, optional `source_set("benchmarks")`, optional `source_set("integrationtests")`, all with `PERFETTO_SDK_DISABLE_SHLIB_EXPORT`.
- Dependencies: `..:shared_lib`, public headers, gtest/gmock or benchmark, base, and test proto targets as needed.
- Integration role: isolates shared-lib validation infrastructure from production builds and gates heavier suites behind build flags.
- Risks: coverage depends on `enable_perfetto_benchmarks` and `enable_perfetto_integration_tests`; disabled flags silently omit those suites.
- Study notes: the export-disable define suggests tests link implementation directly rather than through symbol export mechanics.
