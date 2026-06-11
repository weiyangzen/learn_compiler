# Research: sources/lttng-tools/include/version-git.hpp

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/version-git.hpp`
Small C++ header for build-time git-version reporting. `lttng::get_git_version()` returns the captured `git describe --tags --dirty` string or empty string, and the comment explains the separation from `version.hpp` to isolate rebuild churn caused by a volatile generated include. Integration role is build metadata with minimal dependency fallout. Risk is limited to build-system correctness around the generated `version-git.i` source path.
