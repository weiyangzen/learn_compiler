# Research: sources/mold/third-party/xxhash/Makefile

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/xxhash/Makefile`
- Purpose: central build/test/install script for xxHash library and `xxhsum` CLI, covering static/shared libraries, dispatch builds, cross/run harnesses, package metadata, install layout, and extensive self-tests.
- Important symbols/config: version extraction from `xxhash.h`; automatic `DISPATCH ?= 1` on x86/x64; OS-specific shared library naming and soname handling; key targets `default`, `lib`, `xxhsum`, `check`, `test`, `test-all`, `install`, `uninstall`; compile-time toggles like `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, `XXH_NO_STREAM`, `XXH_NO_STDLIB`, `XXH_INLINE_ALL`.
- Dependencies/integration: drives sub-builds in `tests/`, `tests/bench`, `tests/collisions`, optional fuzzing, CMake verification, pkg-config generation, and platform-specific installation conventions. The GitHub/Appveyor workflows are thin wrappers around these targets.
- Risks: mixes portability logic, testing, packaging, and policy in one file, so changes can have broad side effects. Some shell fragments assume GNU userland tools and POSIX semantics even though Windows support exists through separate environments.
- Study notes: this file defines the supported feature matrix more clearly than prose docs. The `check`, `test-xxhsum-c`, `noxxh3test`, `nostreamtest`, `namespaceTest`, and install/pkg-config rules are especially useful for understanding external ABI expectations.
