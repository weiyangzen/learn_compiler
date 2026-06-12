# Research: sources/rust/src/tools/tidy/src/diagnostics.rs

## Purpose

This module provides shared diagnostic state, check lifecycle tracking, CI/base-commit detection, colorized output, and test-capturable error collection for tidy checks.

## Important APIs and Data Structures

Important APIs are `TidyFlags`, `TidyCtx`, `CheckId`, `FinishedCheck`, `RunningCheck`, `output_message`, color constants, and `StderrForUnitTests`. `TidyCtx` stores synchronized diagnostic state and CI metadata.

## Control Flow

`TidyCtx::new` determines CI mode, initializes shared state, and tries to find the base commit. Checks call `start_check`, emit errors/warnings/messages through `RunningCheck`, and are finalized in `Drop`, which records success/failure and prints status.

## Dependencies

Dependencies are `build_helper` CI/git/stage0 utilities, `termcolor`, synchronized `Arc<Mutex<...>>`, path handling, and standard IO. Test builds use a custom stderr writer so output can be captured.

## Integration Points

It integrates with nearly every tidy module. The base commit supports changed-file filters and removal checks; the bless flag controls rewrite-capable checks.

## Risks

Risks include panics for duplicate check IDs or unfinished checks, lock poisoning if diagnostics panic, and CI-only base-commit errors causing local skips. Drop-based finalization requires `RunningCheck` values to have normal lifetimes.

## Test and Build Signals

Signals are tidy output lines prefixed with check IDs, `into_failed_checks` results, unit tests that inspect `RunningCheck::get_errors`, and CI behavior when the base commit cannot be found.
