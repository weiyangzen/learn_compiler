# Research: sources/ninja/src/build_log_test.cc

## Purpose

`build_log_test.cc` is the unit test suite for `.ninja_log` behavior. It validates serialization, parsing robustness, version handling, duplicate entry semantics, restat, multi-output edges, and recompaction.

## Important APIs/Data Structures

- `BuildLogTest` derives from `StateTestWithBuiltinRules` and `BuildLogUser`, cleaning up a temporary file around each test.
- `BuildLogRecompactTest` overrides `IsPathDead()` to mark `out2` dead.
- `TestDiskInterface` supplies a fixed mtime for restat tests while asserting unused disk methods are not called.
- `kTestFilename` is the shared temporary log path.

## Control Flow

Tests either parse small manifests and call `RecordCommand()` or hand-write `.ninja_log` contents, then load through `BuildLog` and inspect entries. Robustness tests truncate the file at every possible size, insert duplicate version headers, create very long lines, or use unsupported versions. Maintenance tests call `Restat()` with and without filters and trigger recompaction by recording many redundant entries.

## Dependencies

The file depends on the local test framework, `build_log.h`, `util.h`, platform stat/truncate support, and graph state helpers from `StateTestWithBuiltinRules`.

## Integration Points

These tests protect the behavior consumed by `Builder`, `DependencyScan`, and Ninja maintenance tools. They are especially important because `.ninja_log` persists across process runs and must tolerate older, duplicated, malformed, or truncated content.

## Risks

The tests use a fixed filename in the working directory, so parallel execution in the same directory could conflict. Some assertions depend on current log version `v7`. The recompaction test appears to instantiate `log3` but reloads into `log2`, which still validates the final state but may be confusing during maintenance.

## Test/Build Signals

Run the Ninja unit test binary containing `BuildLogTest`. Passing signals include no crashes on truncation, correct latest-entry wins behavior, expected old-version warning, preservation of spaces in output names, correct mtime updates, and dead-output removal during recompaction.
