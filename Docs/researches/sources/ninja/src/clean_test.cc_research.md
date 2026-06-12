# Research: sources/ninja/src/clean_test.cc

## Purpose

`clean_test.cc` validates `Cleaner` behavior against a virtual filesystem and small manifests. It covers normal deletion, dry-run accounting, target/rule/all modes, auxiliary files, dyndep loading, phony rules, removal failures, and dead build-log entries.

## Important APIs and Data Structures

- Fixtures: `CleanTest` and `CleanDeadTest`.
- Key collaborators: `Cleaner`, `StateTestWithBuiltinRules`, `VirtualFileSystem`, `BuildConfig`, `BuildLog`, and `BuildLogUser`.
- Test data uses small inline manifests and `VirtualFileSystem::Create()`, `MakeDir()`, `Stat()`, and `files_removed_`.

## Control Flow

Each test parses a manifest into `state_`, seeds the virtual filesystem, constructs a `Cleaner`, invokes one clean method, and checks `cleaned_files_count()` plus filesystem removal state. Dry-run tests flip `config_.dry_run` and assert files remain present. Dyndep tests create or omit a dyndep file before cleaning. `CleanDeadTest` writes a build log, reloads it, and runs `CleanDead()` against different current manifests.

## Dependencies

The file includes `clean.h`, `build.h`, `util.h`, and `test.h`, with `unistd.h` on non-Windows builds. It depends on manifest parsing helpers, build-log persistence, platform unlink helpers, and virtual filesystem semantics.

## Integration Points

The suite links `Cleaner` with graph parsing, disk abstraction, build-log records, dyndep discovery, rule bindings for `generator`, `depfile`, and `rspfile`, and phony-edge handling. It is the direct regression suite for the `ninja -t clean` behavior surface.

## Risks

The virtual filesystem can differ from real filesystem permissions, symlinks, and platform deletion semantics. The tests focus on graph shapes that fit in memory and do not stress very deep recursion. Dead-log tests use a real temporary file name, so stale files are explicitly unlinked in setup and teardown.

## Test and Build Signals

Passing tests in this file signal correct cleanup counts, deduplication, dry-run behavior, auxiliary file cleanup, phony preservation, dyndep best-effort behavior, and stale-output removal. Build signals include successful linkage with `BuildLogUser` and the virtual filesystem test utilities.
