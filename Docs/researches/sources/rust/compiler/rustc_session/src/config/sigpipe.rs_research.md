# Research: sources/rust/compiler/rustc_session/src/config/sigpipe.rs

## Purpose

This file defines the numeric values used to communicate `SIGPIPE` handling from rustc session configuration to standard library startup behavior.

## Important APIs/Data Structures

The public constants are `DEFAULT = 0`, `INHERIT = 1`, `SIG_IGN = 2`, and `SIG_DFL = 3`. Comments document that the values must stay synchronized with `library/std/src/sys/pal/unix/mod.rs`.

## Control Flow

There is no runtime control flow. The constants are consumed by configuration types, especially `EntryFnType::Main { sigpipe }` in `config.rs`.

## Dependencies

The file has no imports. It depends only on cross-crate agreement with libstd's Unix startup implementation.

## Integration Points

`config.rs` embeds a `u8` sigpipe value in the entry function type. Standard library startup code interprets the same values to decide whether to inherit the parent handler, ignore SIGPIPE, or restore default behavior.

## Risks

The main risk is value drift between rustc and libstd. Because this uses raw `u8` constants rather than a shared public enum, both sides must be manually kept in sync. Incorrect values can change process behavior for CLI programs writing to closed pipes.

## Test/Build Signals

No local tests are present. The build only checks constant definitions. Behavioral coverage would come from integration tests that exercise `-Zon-broken-pipe` or generated program startup.
