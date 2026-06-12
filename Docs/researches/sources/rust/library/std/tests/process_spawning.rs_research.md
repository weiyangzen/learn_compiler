# Research: sources/rust/library/std/tests/process_spawning.rs

## Purpose
This regression test checks that a process can spawn an executable found through a modified `PATH`, using a copied version of the current test binary.

## Important APIs/Data Structures
The test uses `env::current_exe`, `common::tmpdir`, `fs::create_dir_all`, `fs::copy`, `env::split_paths`, `env::join_paths`, `env::consts::EXE_SUFFIX`, and `process::Command`.

## Control Flow
The test finds its current executable, creates a temp child directory, copies the executable there as `mytest` plus the platform executable suffix, appends that directory to `PATH`, and runs `Command::new("mytest").arg("child")`. It then asserts the child status is successful and prints stdout/stderr on failure.

## Dependencies
It depends on filesystem copying, temp directory helpers, PATH parsing/joining, and process spawning. It is disabled for SGX at file level and ignored for Miri, Emscripten, WASI, tvOS, and watchOS.

## Integration Points
This bridges `std::process::Command` executable lookup with environment path construction and platform executable suffix handling.

## Risks
PATH lookup differs by platform, and process spawning may be prohibited on some targets. Copying the currently running executable can fail on filesystems or platforms with restrictive executable semantics.

## Test/Build Signals
The signal is the spawned process exiting successfully. The assertion includes child stdout/stderr to diagnose lookup or execution failures.
