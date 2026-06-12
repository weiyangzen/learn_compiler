# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/src/lib.rs

## Purpose

Exposes the path to the test proc-macro dylib built by the parent fixture build script.

## Important APIs and Data Structures

The single API is `pub static PROC_MACRO_TEST_LOCATION: &str = env!("PROC_MACRO_TEST_LOCATION");`.

## Control Flow

At compile time, `env!` embeds the value emitted by `proc-macro-test/build.rs`. Runtime consumers read the static string and convert it into a path.

## Dependencies

Depends on the build script setting `PROC_MACRO_TEST_LOCATION` before compilation.

## Integration Points

Used by `proc-macro-srv` and `proc-macro-srv-cli` tests to locate the fixture dylib without rebuilding or rediscovering it.

## Risks

The value may be an empty string when the build script detects an unsupported non-nightly environment, so consumers must handle or panic with a clear message.

## Test and Build Signals

Signals are nonempty embedded path and successful downstream dylib loading tests.
