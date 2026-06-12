# Research: sources/ninja/src/real_command_runner.cc

## Purpose
Implements the real subprocess-backed `CommandRunner` used during builds.

## Important APIs/Data Structures
- `RealCommandRunner` implements `CanRunMore`, `StartCommand`, `WaitForCommand`, `WaitForCommandOrJobserverToken`, `GetActiveEdges`, and `Abort`.
- `SubprocessSet` owns running/finished processes.
- `subproc_to_edge_` maps process objects back to build edges.
- Optional `Jobserver::Client` coordinates external job tokens.

## Control Flow
Capacity is computed from configured parallelism, running/finished subprocess counts, optional jobserver mode, and load average, with a progress fallback of one slot. Starting evaluates the edge command and adds a subprocess. Waiting loops until subprocess or jobserver activity, then returns a typed `BuildResult` and releases process ownership.

## Dependencies
Depends on `build.h`, `exit_status.h`, `jobserver.h`, `limits.h`, and `subprocess.h`.

## Integration Points
`CommandRunner::factory` creates this implementation for `Builder`. `ninja.cc` can provide a jobserver client through the builder.

## Risks
Jobserver tokens must be released on abort. Load-average capacity casts floating values to integer capacity. Mapping consistency is critical when subprocess creation or completion fails.

## Test/Build Signals
No direct test in this subset. Integration signals are successful parallel builds, interrupt handling, jobserver token wakeups, and no leaked active edges after abort.
