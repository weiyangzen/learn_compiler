# Research: sources/mold/third-party/tbb/test/common/utils_env.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/utils_env.h`
Small environment-variable wrapper layer. `utils::SetEnv` dispatches to `setenv`, `_putenv_s`, or legacy `_putenv` construction depending on platform/toolchain, and `GetEnv` wraps `std::getenv` while blocking Win8UI. Integration role is test setup/teardown around environment-sensitive TBB features; risk is process-global side effects and OS-specific semantics.
