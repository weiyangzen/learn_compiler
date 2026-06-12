# Research: sources/make/src/remote-stub.c

## Purpose

`remote-stub.c` is the no-op implementation of GNU Make's remote job interface. It provides linkable backend functions when no real remote execution support is configured.

## Important APIs/Data Structures

- `remote_description` is `0`, indicating no named remote backend.
- `remote_setup()` and `remote_cleanup()` are empty lifecycle hooks.
- `start_remote_job_p()` always returns `0`, so no job is selected for remote execution.
- `start_remote_job()` returns `-1` and ignores all job launch arguments.
- `remote_status()` sets `errno = ECHILD` and returns `-1`.
- `block_remote_children()`, `unblock_remote_children()`, and `remote_kill()` are no-op/failure stubs.

## Control Flow

There is no stateful control flow. The job engine can call the standard remote API, but this implementation always declines remote execution and reports no remote children.

## Dependencies

The file includes `makeint.h`, `commands.h`, `filedef.h`, and `job.h` only to satisfy interface types and macros such as `UNUSED`. It has no backend-specific dependencies.

## Integration Points

- Links into builds where remote job support is disabled.
- Preserves the same ABI as real remote backends so the job layer does not need conditional calls.
- Returning `ECHILD` from `remote_status()` lets callers treat remote reaping as empty.

## Risks

- Any caller that invokes `start_remote_job()` after `start_remote_job_p()` returns false would receive failure.
- The interface comment says `*is_remote` semantics in this file as local/nonzero are inconsistent with other comments, so external readers should rely on the job-layer contract rather than the stub's unused arguments.
- Because the stub never changes state, bugs in remote scheduling code can be hidden in non-remote builds.

## Test/Build Signals

- Build tests should confirm this file satisfies all remote interface symbols.
- Runtime signals are that all jobs run locally, remote status reports no children with `ECHILD`, and `remote_description` is null.
