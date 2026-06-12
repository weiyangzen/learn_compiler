# Research: sources/rust/library/std/src/sys/process/mod.rs

## Purpose

This file dispatches process support to the selected platform backend and provides a shared `Command::output` implementation for platforms that support child processes and pipes.

## Important APIs/Data Structures

It selects `unix`, `windows`, `uefi`, `motor`, or `unsupported` as `imp`. It re-exports `ChildPipe`, `Command`, `CommandArgs`, `EnvKey`, `ExitCode`, `ExitStatus`, `ExitStatusError`, `Process`, `Stdio`, `getpid`, `read_output`, plus `getppid` on Unix. It also re-exports `CommandEnvs` and unstable `CommandResolvedEnvs`.

## Control Flow

Compile-time cfg chooses a backend. For supported Unix, Windows, and Motor targets, shared `output` spawns the command with piped stdio, closes stdin, drains stdout/stderr through either direct `read_to_end` or backend `read_output`, waits, and returns status and buffers. Other targets use backend-specific `output`.

## Dependencies

The file depends on sibling process modules, the shared `env` module, `StdioPipes`, pipe read behavior, and cfgs excluding several limited Unix targets.

## Integration Points

This is the system layer under `std::process`. Public `Command`, `Child`, exit status, and output APIs depend on these re-exports and the shared output helper.

## Risks

The shared `output` uses `unwrap` on pipe read results after successful spawn, assuming pipe I/O failures are not recoverable in that context. Cfg boundaries must match each backend's actual spawn and pipe support.

## Test/Build Signals

Build signals are all process backends compiling. Runtime tests should cover `Command::output`, stdin closure, stdout/stderr capture, simultaneous pipe draining, exit status propagation, and unsupported target behavior.
