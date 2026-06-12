# Research: sources/rust/library/std/tests/create_dir_all_bare.rs

## Purpose
This isolated integration test checks that `fs::create_dir_all` works when passed a bare relative directory name while the process current directory is changed to a temporary directory.

## Important APIs/Data Structures
`CurrentDir(PathBuf)` saves the original current directory and restores it on drop. `CurrentDir::with` scopes a CWD change around a closure. The test uses `common::tmpdir()` and `fs::create_dir_all`.

## Control Flow
The test creates a temp directory, switches CWD into it, calls `fs::create_dir_all("create-dir-all-bare")`, and then relies on `Drop` to restore the prior CWD before temp directory cleanup.

## Dependencies
It depends on `std::{env, fs}`, `std::path::{Path, PathBuf}`, and `common::tmpdir`. The whole file is gated away for Emscripten, WASI, and SGX, and the test is ignored for Miri on Windows.

## Integration Points
This is an integration point between current-directory management and recursive directory creation. Its file-level comment explains that it must be separate because changing CWD would otherwise affect other tests in the same process.

## Risks
Global CWD mutation is process-wide and can race or interfere if run alongside other tests. Cleanup can fail on platforms that disallow deleting the current directory, which is why restoration is required before `TempDir` drops.

## Test/Build Signals
Success is `create_dir_all` returning `Ok(())` for a relative path from a changed CWD. Build signals include target cfg gates and Miri platform support.
