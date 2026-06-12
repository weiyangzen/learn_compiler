# Research: sources/rust/src/tools/compiletest/src/diagnostics.rs

## Purpose
Defines compiletest diagnostic macros for fatal errors, nonfatal errors, warnings, and help-style output. The source currently has 46 lines and 1315 bytes, so this report treats the whole listed file as the research unit.

## Important APIs/Data Structures
Provides `fatal!`, `error!`, `warning!`, and `help!` macros with consistent formatting behavior for the rest of compiletest.

## Control Flow
Callers invoke a macro at an error site; the macro formats the message and either panics/exits for fatal conditions or emits diagnostic text for recoverable messages.

## Dependencies
Depends only on standard formatting/panic/output behavior and is imported by compiletest modules through macro visibility.

## Integration Points
Used throughout compiletest parsing, config, and runner code to report user-facing failures consistently.

## Risks
Changing fatal behavior can affect test harness exit codes and CI diagnostics. Macro names are broad and must remain unambiguous in module scope.

## Test/Build Signals
Covered by compiletest crate build and by failure-mode tests that assert stderr or exit behavior.
