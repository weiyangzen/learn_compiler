# Research: sources/llvm-project/llvm/unittests/Support/VirtualFileSystemTest.cpp

Source group: `group-007262-a9e011035254`
Grouped report: `Docs/researches/groups/group-007262-a9e011035254_research.md`

## `sources/llvm-project/llvm/unittests/Support/VirtualFileSystemTest.cpp`
Purpose: exhaustive unit coverage for LLVM VFS layers: `FileSystem` implementations, overlay semantics, YAML-backed redirecting VFS, path normalization, iteration, working-directory behavior, symlinks/hardlinks, printing, and tracing.

Important symbols/configuration:
- `DummyFile`, `DummyFileSystem`, `ErrorDummyFileSystem`, `NoStatusDummyFileSystem` provide controllable fake backends for `status`, `openFileForRead`, `exists`, `getRealPath`, CWD, and directory iteration.
- `getPosixPath()` normalizes path assertions across host path styles.
- `checkContents()` sorts iterator output before comparison, signaling iteration order is intentionally unspecified.
- `VFSFromYAMLTest` wraps `getVFSFromYAML`/`RedirectingFileSystem::create` and counts parse diagnostics via `CountingDiagHandler`.

Dependencies:
- Core VFS APIs from `llvm/Support/VirtualFileSystem.h`.
- Real filesystem/temp helpers: `TempDir`, `TempFile`, `TempLink`.
- Platform gates via `LLVM_ON_UNIX`, `_WIN32`, `__CYGWIN__`.
- YAML/redirecting behavior is validated only through public construction APIs and returned `Status` metadata.

Integration role:
- Defines behavioral contracts for `OverlayFileSystem`, `ProxyFileSystem`, `RedirectingFileSystem`, `InMemoryFileSystem`, `YAMLVFSWriter`, and `TracingFileSystem`.
- Confirms subtle API guarantees: topmost overlay wins, merged dirs inherit upper permissions, requested-vs-external path exposure via `ExposesExternalVFSPath`, `exists()` fast-path usage, stable `UniqueID` expectations, redirect modes (`fallthrough`, `fallback`, `redirect-only`), and recursive iteration semantics including `no_push()`.

Risks:
- Heavy platform-conditional expectations; Windows vs Unix path/name/UID behavior differs materially.
- Some tests intentionally depend on unresolved vs resolved path reporting, so refactors in path canonicalization can break many assertions.
- `DummyFileSystem::DirIterImpl` is simplistic and only models direct-child detection by string inspection; it is good for overlay tests but not a full filesystem model.
- YAML validation expectations are broad and brittle; parser diagnostics count (`NumDiagnostics`) is part of the contract here.

Study notes:
- Best entry points are the clustered test groups: overlay resolution, `InMemoryFileSystem` path/symlink/hardlink semantics, then `VFSFromYAMLTest` for redirecting policy.
- Pay attention to name-reporting expectations: many tests distinguish stored target path, requested path, and real path.
- The `Visit`, `PrintOutput`, and `Used` tests reveal intended introspection/debug APIs, not just data access.
