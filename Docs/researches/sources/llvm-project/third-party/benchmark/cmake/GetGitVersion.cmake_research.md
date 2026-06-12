# Research: sources/llvm-project/third-party/benchmark/cmake/GetGitVersion.cmake

## Purpose

`GetGitVersion.cmake` derives a Google Benchmark version string from Git tags.

## Important APIs and Data Structures

It defines `get_git_version(var)` and uses `GIT_EXECUTABLE` from `find_package(Git)`.

## Control Flow

When called, the function runs `git describe --tags --match "v[0-9]*.[0-9]*.[0-9]*" --abbrev=8 --dirty` in `PROJECT_SOURCE_DIR`. If Git is unavailable or the command fails, it returns `v0.0.0`.

## Dependencies

It depends on CMake's Git package discovery and a repository with version tags matching the expected pattern.

## Integration Points

The top-level benchmark `CMakeLists.txt` uses this result to choose between Git-derived versioning and the `project()` version.

## Risks

Vendored source snapshots without `.git` metadata fall back to `v0.0.0`, so downstream code must provide a project-version fallback as this build does.

## Test and Build Signals

Signals include a nonzero version string in CMake status output and correct fallback behavior outside a Git checkout.
