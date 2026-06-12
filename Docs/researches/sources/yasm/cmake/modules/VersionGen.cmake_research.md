# Research: sources/yasm/cmake/modules/VersionGen.cmake

## Purpose
This CMake module implements Yasm version discovery equivalent to the shell version generator for CMake builds.

## Important APIs/Data Structures
The important API is macro `VERSION_GEN(_version _version_file _default_version)`. Internal variables include `_vn`, `_git_vn`, `_merge_base`, `_rev_list`, `_vc`, and the output variable named by `_version`.

## Control Flow
The macro reads a release `version` file if present, otherwise tries `git describe`; it special-cases old `v0.1.0` descriptions by counting commits since the default-version merge base; appends dirty status for local changes; converts dashes to dots; strips leading `v`; writes the version file when changed; and sets the caller's version variable.

## Dependencies
Depends on CMake `execute_process`, Git, tag naming conventions, and filesystem access to the source and binary directories.

## Integration Points
Included by top-level `CMakeLists.txt` to set `PACKAGE_VERSION` and create `YASM-VERSION-FILE` in CMake builds.

## Risks
Version behavior must stay aligned with `YASM-VERSION-GEN.sh`. Dirty detection can include generated or untracked-relevant changes depending on Git state. The old-tag special case is historical and may be surprising.

## Test/Build Signals
CMake configure output and the generated version file are validation signals.
