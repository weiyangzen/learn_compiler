# Research: sources/perfetto/src/base/test/status_matchers.h

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/status_matchers.h`
Header-only gMock matchers and macros for `base::Status` / `StatusOr<T>` assertions, plus `PrintTo` overloads for readable failures. Important symbols are `IsOk`, `IsError`, `EXPECT_OK`, `ASSERT_OK`, and `ASSERT_OK_AND_ASSIGN`; dependencies are status types and gTest/gMock. Risk/study point: `ASSERT_OK_AND_ASSIGN` evaluates `rhs` once via a generated temporary, but the fallback `decltype(rhs)::value_type{}` path assumes that nested alias exists.
