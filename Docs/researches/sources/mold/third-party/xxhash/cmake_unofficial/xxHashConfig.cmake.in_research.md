# Research: sources/mold/third-party/xxhash/cmake_unofficial/xxHashConfig.cmake.in

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/cmake_unofficial/xxHashConfig.cmake.in`
Purpose: installed CMake package config template. Important behavior: expands `@PACKAGE_INIT@` and includes generated `xxHashTargets.cmake`. Integration role: consumer-side entrypoint for `find_package(xxHash)`. Risks/study notes: intentionally minimal; all meaningful target definitions come from exported targets.
