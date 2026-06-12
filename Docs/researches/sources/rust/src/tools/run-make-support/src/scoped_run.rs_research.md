# Research: sources/rust/src/tools/run-make-support/src/scoped_run.rs

## Purpose
This module provides scoped execution helpers that temporarily alter filesystem context or permissions for tests and restore state afterward.

## Important APIs/Data Structures
Public helpers include `run_in_tmpdir` and `test_while_readonly`, returning or executing closures under controlled temporary-directory or read-only conditions.

## Control Flow
The helpers capture current state, create or modify the test environment, run caller closures, and then restore the previous directory/permissions or clean temporary resources.

## Dependencies
It depends on run-make-support filesystem/environment helpers, `tempfile`, and std path/permission APIs.

## Integration Points
Tests use these helpers to isolate generated files or validate read-only behavior without duplicating setup/teardown logic.

## Risks
Permission semantics differ across platforms. Panics inside closures must still allow destructors/restoration paths to run; aborts or process exits would bypass cleanup.

## Test/Build Signals
Downstream tests passing under scoped conditions validate behavior. Failures usually show as cleanup, permission, or current-directory panics.
