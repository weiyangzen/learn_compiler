# Research: sources/rust/library/test/src/term.rs

## Purpose
Defines libtest's terminal abstraction for colored output.

## Important APIs/data structures
Exports `TerminfoTerminal`, Windows-only `WinConsole`, `StdoutTerminal`, `stdout`, color constants, and the `Terminal` trait with `fg` and `reset`.

## Control flow
On non-Windows, `stdout` returns a terminfo-backed terminal if one can be constructed. On Windows, it first tries terminfo and falls back to `WinConsole`.

## Dependencies
Depends on `std::io`, `terminfo`, and Windows console support behind cfg.

## Integration points
Formatters use `Terminal` through `console::OutputLocation::Pretty` to color status words.

## Risks
Terminal creation can fail and force raw output. Color reset does not flush by contract, so callers must flush when needed.

## Test/build signals
Build cfgs validate Windows and non-Windows module paths. Runtime signal is colorized output when stdout supports terminal capabilities.
