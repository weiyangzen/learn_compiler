# Research: sources/ninja/src/exit_status.h

## Purpose

Defines platform-appropriate process exit status values for Ninja.

## Important APIs/Data Structures

Uses `EXIT_STATUS_TYPE` as `unsigned long` on Windows and `int` elsewhere, then declares enum values `ExitSuccess`, `ExitFailure`, and `ExitInterrupted = 130`.

## Control Flow

There is no runtime control flow; the header supplies constants and underlying type selection at compile time.

## Dependencies

Depends only on preprocessor platform detection.

## Integration Points

Used by command-line entry points and process-control code that must return conventional success, failure, or interrupted statuses.

## Risks

Changing numeric values can break shell expectations and scripts; Windows type choice must match platform process APIs.

## Test/Build Signals

Build signal is successful compilation on both Windows and POSIX; runtime signals come from higher-level CLI tests if present.
