# Research: sources/ninja/src/build.h

## Purpose

`build.h` declares Ninja's build planning and execution interfaces. It exposes `Plan`, `CommandRunner`, `BuildConfig`, and `Builder`, which together define how targets are selected, commands are run, and build state is reported.

## Important APIs/Data Structures

- `Plan` stores target order, wanted edge states, the ready priority queue, and counts for command and wanted edges.
- `Plan::Want` distinguishes edges that are not needed, wanted but unscheduled, and scheduled but unfinished.
- `CommandRunner` abstracts subprocess execution through `CanRunMore()`, `StartCommand()`, `WaitForCommand()`, and optional jobserver-aware waiting.
- `BuildConfig` carries verbosity, dry-run mode, parallelism, jobserver disabling, failure allowance, load limit, status format, and depfile parser options.
- `Builder` owns build orchestration methods such as `AddTarget`, `AlreadyUpToDate`, `Build`, `StartEdge`, `FinishCommand`, `LoadDyndeps`, and cleanup.

## Control Flow

The header defines the public sequencing expected by callers: construct a `Builder`, add one or more targets, check `AlreadyUpToDate()`, then call `Build()`. Internally, `Plan` recursively marks needed edges, prepares the ready queue, returns work, and is updated as edges finish. `CommandRunner` implementations supply the blocking and nonblocking command lifecycle used by `Builder`.

## Dependencies

The header includes `build_result.h`, `depfile_parser.h`, `exit_status.h`, `graph.h`, `jobserver.h`, and `util.h`, and forward-declares logs, disk, state, status, edge, node, and explanations types.

## Integration Points

Ninja's main executable configures `BuildConfig`, constructs `Builder`, and consumes `ExitStatus`. Tests use `CommandRunner` abstraction and `Builder::SetBuildLog()` to isolate behavior. Platform-specific subprocess implementations satisfy `CommandRunner::factory()`.

## Risks

Because `BuildConfig` fields have defaults, callers must explicitly set non-default behavior before building. `Plan` exposes some state inspection but keeps most scheduling invariants private. `Builder` is non-copyable by private undeclared copy operations. Misusing `Build()` when `AlreadyUpToDate()` is true violates the documented precondition.

## Test/Build Signals

Successful compilation validates interface consistency. Behavioral coverage is provided by build, jobserver, dyndep, status, depfile, and output tests that instantiate `Builder` paths through either unit tests or the Ninja CLI.
