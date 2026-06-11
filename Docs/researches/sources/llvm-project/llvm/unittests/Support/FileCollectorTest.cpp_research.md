# Research: sources/llvm-project/llvm/unittests/Support/FileCollectorTest.cpp

Source group: `group-007258-55bc7296aef9`
Grouped report: `Docs/researches/groups/group-007258-55bc7296aef9_research.md`

## `sources/llvm-project/llvm/unittests/Support/FileCollectorTest.cpp`
- Purpose: tests `FileCollector` bookkeeping, directory walking, file copying, VFS-access recording, and symlink handling.
- Important symbols: `TestingFileCollector` exposes protected `Root`, `Seen`, and `VFSWriter`; `createCollectorVFS`; `copyFiles`; YAML VFS mapping comparisons via overloaded `operator==` for `YAMLVFSEntry`.
- Dependencies: `llvm/Support/FileCollector.h`, `FileSystem.h`, `llvm/Testing/Support/SupportHelpers.h`, `gtest`, `gmock`, temp helpers `TempDir`, `TempFile`, `TempLink`.
- Integration role: validates reproducer-style capture of accessed files/directories and emitted virtual filesystem mappings.
- Risks/study notes: several tests are `#ifndef _WIN32`; symlink canonicalization and `..` normalization are explicitly important; one comment/code mismatch exists in `copyFiles` around `stop_on_error`, so the implementation signature is worth checking directly.
