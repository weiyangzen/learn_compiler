# Research: sources/ninja/src/status.h

## Purpose
Defines the abstract build status reporting interface used by the builder and implemented by human-readable status printers.

## Important APIs/Data Structures
- Pure virtual callbacks for plan edge addition/removal, edge start/finish, build start/finish, explanations, newlines, and info/warning/error messages.
- `Status::factory` creates the concrete implementation.
- Uses `ExitStatus` and forward-declared `BuildConfig`, `Edge`, and `Explanations`.

## Control Flow
The interface models build progress as callback events from the planner/builder. Implementations maintain counters and decide how to print or suppress output.

## Dependencies
Includes `<string>` and `exit_status.h`.

## Integration Points
`ninja.cc` creates a `Status` via the factory and passes it into `Builder`. `status_printer.cc` implements the interface.

## Risks
Implementations must be robust to callback ordering from the build engine. `BuildEdgeFinished` receives output text and exit status, making output handling part of the status contract.

## Test/Build Signals
`status_test.cc` checks formatting on the concrete printer; full build runs validate callback integration.
