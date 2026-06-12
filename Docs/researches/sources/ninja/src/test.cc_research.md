# Research: sources/ninja/src/test.cc

## Purpose
This file implements shared test utilities for Ninja's C++ unit tests. It provides manifest parsing assertions, graph consistency checks, an in-memory disk implementation, temporary directory handling, and RAII cleanup for file paths.

## Important APIs/data structures
`StateTestWithBuiltinRules` initializes a `State` with a built-in `cat` rule. `AssertParse`, `AssertHash`, and `VerifyGraph` centralize common assertions. `VirtualFileSystem` implements `DiskInterface` with maps and access logs. `ScopedTempDir` creates and later removes temporary working directories. `ScopedFilePath` removes a single file unless released.

## Control flow
`AssertParse` constructs a `ManifestParser`, parses test input, checks no error, then calls `VerifyGraph`. `VerifyGraph` validates every edge has outputs, input nodes point back through out edges, output nodes point to the edge, and the union of node-linked edges equals `state.edges_`. `VirtualFileSystem` methods update or query in-memory file maps. `ScopedTempDir::CreateAndEnter` switches into the system temp directory, creates a unique subdirectory, and enters it; `Cleanup` returns to the original temp root and removes the directory tree.

## Dependencies
The file depends on `test.h`, `build_log.h`, `graph.h`, `manifest_parser.h`, and `util.h`. Platform dependencies include `mkdtemp`, `chdir`, `system`, `_mktemp_s`, `_mkdir`, `GetTempPath`, and `platformAwareUnlink`.

## Integration points
Most Ninja unit tests can use these helpers instead of manually constructing manifest states or disk fakes. `VirtualFileSystem` integrates with code expecting `DiskInterface` or `FileReader`. `ScopedFilePath` supports tests that create real files in the working directory.

## Risks
`ScopedTempDir::Cleanup` uses shell commands (`rm -rf` or `rmdir /s /q`) built from generated directory names; the generated names are controlled but still make cleanup behavior platform-sensitive. `VirtualFileSystem::Stat` uses `0` for missing files and `-1` for errors, matching Ninja's timestamp conventions but requiring tests to set `stat_error` carefully. Move assignment for `ScopedFilePath` manually destroys and placement-news the object, which is correct but easy to misuse if fields change.

## Test/build signals
This file is itself test infrastructure. Its correctness is signaled indirectly by the broader C++ test suite, especially parser, graph, build log, and disk-interface tests.
