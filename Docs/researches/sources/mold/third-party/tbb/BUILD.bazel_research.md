# Research: sources/mold/third-party/tbb/BUILD.bazel

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/BUILD.bazel`
Community-maintained Bazel build defining `cc_library` targets for `tbb`, `tbbmalloc`, and `tbbmalloc_proxy`, plus a small set of `cc_test`s. Important configuration includes platform `select()` logic for headers, `-mwaitpkg`, pthread/dl/rt link flags, `__TBB_BUILD`/`__TBBMALLOC_BUILD`, and x86_64-only ITT tooling sources. Study note: maintainers explicitly disclaim internal Bazel use, so this file is an integration layer with higher drift/security risk than the CMake build.
