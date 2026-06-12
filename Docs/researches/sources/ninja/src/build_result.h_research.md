# Research: sources/ninja/src/build_result.h

## Purpose

`build_result.h` defines `BuildResult`, a variant-based return type used by command runners to report command completion, jobserver token availability, interruption, or no more work.

## Important APIs/Data Structures

- `BuildResult::CommandCompleted` contains an `Edge*`, an `ExitStatus`, optional command output, and `success()`.
- `JobserverTokenAvailable`, `Interrupted`, and `Finished` are marker result structs with default statuses.
- `state_` is a `std::variant` over `std::monostate` and the four result states.
- Helper predicates include `finished()`, `interrupted()`, `jobserver_token_available()`, and `command_completed()`.
- `exit_status()`, `success()`, and `GetCommandCompleted()` provide common accessors.

## Control Flow

`CommandRunner` implementations construct `BuildResult` from one of the state structs. `Builder::Build()` switches through the predicate helpers: finished is unexpected with pending commands, interrupted stops the build, command completion flows into `FinishCommand()`, and jobserver token availability causes the scheduler loop to try starting more work.

## Dependencies

The header depends on C++17 `std::variant`, `string`, `utility`, `exit_status.h`, and a forward declaration of `Edge`.

## Integration Points

This type is shared by dry-run, fake test runners, and real subprocess runners. It also carries the jobserver-notification state needed by `WaitForCommandOrJobserverToken()` without overloading command completion.

## Risks

`GetCommandCompleted()` has a documented runtime error if called for another state. A default-constructed result has `std::monostate`; its `exit_status()` maps to failure, so producers should set a real state before returning. Constructors take `ExitStatus&` rather than by value, which works for lvalues but is more restrictive than necessary.

## Test/Build Signals

Compilation requires C++17 variant support. Behavioral signals come from build, jobserver, and output tests that exercise interrupted builds, command failures, dry-run finished states, and token-available wakeups.
