# Research: sources/ninja/src/deps_log_test.cc

## Purpose

Exercises persistence and recovery behavior for Ninja dependency log files, especially path records, deps records, recompaction, truncation, and malformed binary input.

## Important APIs/Data Structures

Defines the `DepsLogTest` fixture around a temporary log path, uses `State`, `DepsLog`, `Node`, `RealDiskInterface`, `platformAwareUnlink`, and `Truncate` to write, corrupt, reload, and inspect dependency records.

## Control Flow

Tests create graph nodes, record deps, close and reload logs, then compare node ids, mtime values, dep arrays, reverse-dependency lookup, and file sizes. Corruption tests mutate the binary header or record fields before reloading.

## Dependencies

Depends on `deps_log.h`, `graph.h`, `disk_interface.h`, `util.h`, `test.h`, and platform stat/unlink APIs.

## Integration Points

Validates the implicit dependency path used later by `ImplicitDepLoader` in `graph.cc`; the log must map output nodes to header nodes and survive append/recovery cycles.

## Risks

Coverage is sensitive to host endianness, large-file stat variants, and binary record layout. Duplicate path recovery shows that accepting a structurally valid but semantically invalid record can poison subsequent loads.

## Test/Build Signals

Run through Ninja unit tests. Signals include `LOAD_SUCCESS`, exact recovery messages such as bad signature or premature EOF, stable node ids, and shrinking file sizes after recompaction.
