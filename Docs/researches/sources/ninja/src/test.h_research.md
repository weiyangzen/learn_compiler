# Research: sources/ninja/src/test.h

## Purpose
This header declares shared Ninja test support types and assertion helpers. It gives unit tests a compact way to parse manifests, inspect graph state, fake disk behavior, and manage temporary files/directories.

## Important APIs/data structures
Primary declarations are `StateTestWithBuiltinRules`, `AssertParse`, `AssertHash`, `VerifyGraph`, `VirtualFileSystem`, `ScopedTempDir`, and `ScopedFilePath`. `VirtualFileSystem::Entry` stores fake mtime, optional stat error, and file contents. The fake filesystem records directories made, files read, files removed, and files created.

## Control flow
Tests instantiate `StateTestWithBuiltinRules` to get a `State` with a `cat` rule. They call `AssertParse` for manifest snippets and use `GetNode` for short path lookup. Code under test calls the `DiskInterface` methods on `VirtualFileSystem`, which mutate or query the in-memory maps. `ScopedTempDir` and `ScopedFilePath` provide setup/teardown lifetimes.

## Dependencies
The header includes GoogleTest and Ninja core headers `disk_interface.h`, `manifest_parser.h`, and `state.h`. Implementations live in `test.cc`.

## Integration points
This is included by many unit tests, including `subprocess_test.cc` and `util_test.cc`. It bridges production interfaces (`DiskInterface`, `ManifestParser`, `State`) with test-only state inspection.

## Risks
The fake filesystem is intentionally partial and may not model directories, permissions, symlinks, or platform-specific path behavior. `GetNode` asserts that paths do not contain separators, so tests needing nested paths must use lower-level state APIs. Because helper assertions call GoogleTest macros internally, failures may be reported at helper locations rather than test call sites.

## Test/build signals
Build success requires GoogleTest and the referenced Ninja headers. Runtime confidence comes from all tests that rely on the helper infrastructure.
