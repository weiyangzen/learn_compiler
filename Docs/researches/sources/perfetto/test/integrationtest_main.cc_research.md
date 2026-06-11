# Research: sources/perfetto/test/integrationtest_main.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/integrationtest_main.cc`
Purpose: custom `main()` for integration tests with pre-GTest initializer hooks. Important symbols: two static function pointers, corresponding register functions with `PERFETTO_CHECK` single-registration enforcement, and `main()` invoking registered initializers before `InitGoogleTest`/`RUN_ALL_TESTS()`. Dependencies: logging check macro and gtest. Integration role: executable entry point for suites needing setup beyond plain gtest main. Risk/study note: only one initializer of each category can be registered.
