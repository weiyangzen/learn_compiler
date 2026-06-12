# Research: sources/rust/library/std/tests/win_delete_self.rs

## Purpose
This Windows-only test verifies that attempting to delete the currently running executable fails, matching Windows file-locking semantics.

## Important APIs/Data Structures
- `std::env::current_exe` finds the running binary path.
- `std::fs::remove_file` is expected to return an error for that path.

## Control Flow
The test obtains the current executable path and asserts that removing it returns `Err`.

## Dependencies
The file is gated by `#![cfg(windows)]` and uses only standard environment and filesystem APIs. It is ignored under Miri because `remove_file` does not work there on Windows.

## Integration Points
It validates std filesystem behavior against Windows kernel executable locking behavior.

## Risks
The expected behavior is platform-specific; running it outside Windows is prevented by cfg. Environment or test harness layouts that do not expose a conventional executable path would affect the test.

## Test/Build Signals
Passing on Windows means `remove_file(current_exe())` reports failure while the process is running.
