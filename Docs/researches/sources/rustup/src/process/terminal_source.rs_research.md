# Research: sources/rustup/src/process/terminal_source.rs

## Purpose

This module implements rustup's color-aware terminal writer abstraction. It supports stdout, stderr, and test writers while satisfying `indicatif::TermLike` and `tracing_subscriber::fmt::MakeWriter`.

## Important APIs and Data Structures

`ColorableTerminal` stores a `TerminalInner`, tty flag, `ColorChoice`, and optional width override. Constructors are `stdout`, `stderr`, and test-only `test`. `ColorableTerminalLocked` wraps locked stdout/stderr or test writer streams and implements `Write`. `StreamSelector` chooses the underlying stream. `TerminalInner` stores auto-color streams or stripped/styled test writers.

## Control Flow

Construction asks `Process::color_choice` whether color should be emitted. Test writers preserve styling only when color is forced, otherwise `StripStream` removes escape sequences. `lock` returns a locked writer with the same color choice. The `TermLike` implementation reports width from `RUSTUP_TERM_WIDTH` or console size and writes ANSI cursor movement/clear-line sequences, treating zero-distance movement as a no-op.

## Dependencies

It depends on `anstream`, `console::Term`, `indicatif::TermLike`, `tracing_subscriber::fmt::MakeWriter`, process color policy, and test `TestWriter`.

## Integration Points

CLI output, progress bars, and tracing subscribers use this type for terminal-aware output. `Process::progress_draw_target` wraps it in an indicatif draw target.

## Risks

Cursor movement writes ANSI sequences directly and assumes consumers understand them. Width defaults to stdout terminal size even for stderr instances. Test behavior strips styling unless color is forced, so assertions must choose expected output accordingly.

## Test/Build Signals

No local tests exist here, but `process.rs` tests color choice and CLI tests indirectly validate styled/stripped output and progress behavior.
