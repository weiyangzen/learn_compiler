# Research: sources/mold/third-party/tbb/test/tbb/test_handle_perror.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_handle_perror.cpp`
- Purpose: direct test of internal error-reporting path `tbb::detail::r1::handle_perror`.
- Important symbols/configuration: forces `__TBB_NO_IMPLICIT_LINKAGE`, includes internal sources `assert_impl.h` and `exception.cpp`, and overrides `tbb::detail::r1::terminate_on_exception()` to return `false`.
- Dependencies: internal oneTBB implementation files and `oneapi/tbb/detail/_exception.h`; relies on `errno`/`strerror`.
- Integration role: validates thrown `std::runtime_error` formatting from internal perror-style exception generation.
- Risks: directly compiling `.cpp` implementation files into the test is brittle and tightly bound to upstream internal layout; exception-only coverage behind `TBB_USE_EXCEPTIONS`.
- Study notes: this is an internal-linkage/unit-style test, not a public API test; useful when tracking how vendored TBB surfaces OS errors.
