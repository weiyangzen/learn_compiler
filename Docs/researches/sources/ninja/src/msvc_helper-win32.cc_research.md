# Research: sources/ninja/src/msvc_helper-win32.cc

## Purpose
Implements Windows-specific support for wrapping `cl.exe`, capturing stdout, and escaping MSVC header paths for depfiles.

## Important APIs/Data Structures
- `EscapeForDepfile` replaces spaces with escaped spaces.
- `CLWrapper::Run` launches a command with optional environment block and captures stdout.
- Local `Replace` helper performs repeated string replacement.

## Control Flow
`Run` creates inheritable handles, opens `NUL` for stdin, creates a stdout pipe, starts the process with stderr inherited, closes parent copies, reads stdout until EOF/broken pipe, waits for process exit, collects exit code, closes handles, and returns the code.

## Dependencies
Depends on Windows APIs and `util.h` fatal/error helpers.

## Integration Points
`msvc_helper_main-win32.cc` uses `CLWrapper` to run `cl.exe`; tests validate env block injection and stdout/stderr separation.

## Risks
Command string is passed mutable to `CreateProcessA` via cast. Handle inheritance must be exact to avoid deadlocks. Only stdout is captured; stderr remains direct console output by design.

## Test/Build Signals
`msvc_helper_test.cc` runs Windows command-shell cases for env blocks and stderr behavior.
