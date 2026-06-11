# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_assert.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_assert.h`
- Purpose: defines TBB assertion API and macros, with separate handling for TBB malloc builds versus normal TBB.
- Important symbols: exported `assertion_failure(...)`; macros `__TBB_ASSERT_RELEASE`, `__TBB_ASSERT`, and `__TBB_ASSERT_EX`.
- Configuration: behavior depends on `__TBBMALLOC_BUILD` and `TBB_USE_ASSERT`. In non-assert builds, `__TBB_ASSERT` is a no-op and `__TBB_ASSERT_EX` preserves expression evaluation shape to suppress warnings.
- Dependencies: `_config.h`.
- Integration role: common diagnostic surface across the entire library, including internal consistency checks in concurrent containers.
- Risks: many safety checks disappear in release builds, so assertions document invariants more than enforce runtime safety.
- Study notes: when reading other files, asserted conditions often reveal the intended synchronization or structural invariant.
