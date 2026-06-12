# Research: sources/rust-clippy/clippy_lints/src/methods/suspicious_command_arg_space.rs

## Purpose
Warns when `Command::arg` is passed a string that appears to contain multiple shell-style arguments separated by spaces.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the command receiver, argument, and diagnostic span.

## Control Flow
The check verifies the receiver is a process `Command`-like value and the argument is a suspicious string literal containing spaces. It emits a diagnostic suggesting separate `.arg` calls or `.args`.

## Dependencies
Uses HIR literal inspection, type/path recognition, source snippets, and diagnostics.

## Integration Points
Emits `SUSPICIOUS_COMMAND_ARG_SPACE` from the methods lint module for candidate `arg` calls.

## Risks
Some command arguments legitimately contain spaces, so the lint must focus on highly suspicious option/value strings rather than all spaces.

## Test/Build Signals
Tests should include flag strings with spaces, quoted paths, `.args` alternatives, non-literal arguments, and non-command receivers.
