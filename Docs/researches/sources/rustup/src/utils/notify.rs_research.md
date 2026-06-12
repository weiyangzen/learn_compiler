# Research: sources/rustup/src/utils/notify.rs

## Purpose

This small module adapts `tracing::Level` values into rustup's displayable notification level representation. It provides a stable lower-case string form for trace, debug, info, warn, and error levels.

## Important APIs/Data Structures

- `NotificationLevel` enumerates `Trace`, `Debug`, `Info`, `Warn`, and `Error`.
- Its `Display` implementation emits lower-case text: `trace`, `debug`, `info`, `warn`, or `error`.
- `From<Level>` maps `tracing::Level` constants to `NotificationLevel`.

## Control Flow

Conversion is a direct match from the tracing level. Formatting is a direct match from the enum variant to a string literal. There is no state and no fallible path.

## Dependencies

The module depends on `std::fmt` and `tracing::Level`.

## Integration Points

This type is intended for code that bridges tracing events or notifications into user-facing or structured output that needs rustup's level labels. It sits under `utils`, so broader CLI or logging code can import it without depending directly on formatting choices.

## Risks

The main risk is semantic drift if tracing levels or rustup notification labels change elsewhere. Because `Display` is likely used in output, casing changes would affect snapshots or consumers that compare strings.

## Test/Build Signals

There are no local tests in this file. Build coverage checks exhaustive matching against current `tracing::Level` variants. Output-oriented tests that assert `info`, `warn`, or `error` prefixes would catch integration regressions.
