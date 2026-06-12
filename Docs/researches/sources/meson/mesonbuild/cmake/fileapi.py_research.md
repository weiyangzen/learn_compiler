# Research: sources/meson/mesonbuild/cmake/fileapi.py

## Purpose

`fileapi.py` talks to CMake's file API and converts reply JSON into Meson's internal CMake codemodel classes. It requests codemodel, cache, and CMake file information, resolves reply-file references, strips unused graph data, and exposes build targets, source files, and project version.

## Important APIs/Data Structures

- `CMakeFileAPI(build_dir)` manages `.cmake/api/v1` request and reply directories.
- `setup_request()` writes `query/client-meson/query.json` requesting `codemodel`, `cache`, and `cmakeFiles`.
- `load_reply()` loads the reply index, resolves `jsonFile` references, writes debug `fileAPI.json`, and dispatches object parsing.
- `get_cmake_sources()`, `get_cmake_configurations()`, and `get_project_version()` expose parsed results.
- Parser methods:
  - `_parse_codemodel()` builds `CMakeConfiguration` trees with projects and targets.
  - `_parse_cmakeFiles()` records CMake input files.
  - `_parse_cache()` extracts `CMAKE_PROJECT_VERSION`.
- `STRIP_KEYS` removes heavy or unused metadata before parsing.

## Control Flow

Meson first calls `setup_request()` before running CMake. After CMake configures the build directory, `load_reply()` locates an `index-*.json` file, loads it, strips unused data, recursively resolves referenced JSON files, strips again, and writes a debug copy.

Codemodel parsing resolves source/build directories, project directory indexes, target references, compile groups, source indexes, install destinations, artifacts, link fragments, include paths, and generated-source state. The resulting dictionaries are shaped to match the older CMake server-style structures consumed by `common.py`.

## Dependencies

- `common.CMakeException`, `CMakeBuildFile`, and `CMakeConfiguration`.
- `mlog.cmd_ci_include()` to expose generated debug JSON in CI logs.
- `pathlib.Path`, `json`, `re`, and typing helpers.

## Integration Points

- `CMakeInterpreter.initialise()` calls `load_reply()`, then consumes CMake sources, codemodel configurations, and project version.
- `common.py` receives normalized target dictionaries from `_parse_codemodel()`.
- The debug `fileAPI.json` helps diagnose CMake-to-Meson translation problems.

## Risks

- `load_reply()` picks the first matching index file in directory iteration order, which may be ambiguous if stale replies exist.
- File-API schema changes can break assumptions about keys such as `compileGroups`, `commandFragments`, `directoryIndexes`, and install destinations.
- Link fragments are rejoined into strings and later split again, so quoting and spaces can be lossy.
- Object libraries and targets without compile groups require fallback dummy file groups, which can miss compile metadata.
- The parser ignores some newer file-API fields, including explicit dependency structures.

## Test/Build Signals

- A successful CMake configure should create `.cmake/api/v1/reply/index-*.json`.
- Meson should write a debug `fileAPI.json` next to the CMake build directory.
- Parsed targets should include artifacts, file groups, includes, install paths, and generated-source split.
- Missing reply directories or index files should raise `CMakeException` with file-API-specific messages.
