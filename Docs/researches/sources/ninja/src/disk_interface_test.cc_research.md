# Research: sources/ninja/src/disk_interface_test.cc

## Purpose

Tests the real disk adapter and selected graph stat interactions using temporary directories and a small fake disk implementation.

## Important APIs/Data Structures

Defines `DiskInterfaceTest` with `ScopedTempDir`, helper `Touch`, and `RealDiskInterface`; defines `StatTest`, a `DiskInterface` plus `StateTestWithBuiltinRules`, to record stat traversal order.

## Control Flow

Tests create files/directories/symlinks, call `Stat`, `ReadFile`, `MakeDirs`, and `RemoveFile`, then assert statuses and errors. Graph tests parse small build graphs and call `Node::Stat` and `DependencyScan::RecomputeDirty`.

## Dependencies

Depends on `disk_interface.h`, `graph.h`, `test.h`, stdio, asserts, and Windows symlink/attribute APIs where applicable.

## Integration Points

Locks down the behavior expected by `Node::Stat`, recursive dirty scanning, and cleanup tools that remove files or directories.

## Risks

Platform branches can hide regressions on the other OS. Tests that touch symlink or Windows long-path behavior depend on environment permissions and OS support.

## Test/Build Signals

Run as part of the Ninja unit test binary; signals include empty error strings for missing stat paths, positive mtimes for existing files, correct remove return codes, and expected stat order.
