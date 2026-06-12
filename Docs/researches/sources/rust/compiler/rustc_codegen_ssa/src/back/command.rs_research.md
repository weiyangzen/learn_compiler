# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/command.rs

## Purpose

This file defines a thin wrapper around `std::process::Command` that records linker program, arguments, and environment mutations before materializing a real process command. The wrapper exists so link construction can inspect, clone, debug-print, mutate, and response-file-fallback the linker invocation after arguments have been accumulated.

It also estimates whether a command line is likely to exceed host process-spawn limits, which lets `link.rs` skip a doomed spawn attempt and use an `@` response file earlier.

## Important APIs and Data Structures

`Command` stores a `Program`, ordered argument vector, added environment pairs, removed environment keys, and an `env_clear` flag. It derives `Clone` so `link.rs` can create a response-file version while retaining the original command for diagnostics.

`Program` has three modes: `Normal`, `CmdBatScript`, and `Lld`. `CmdBatScript` runs through `cmd /c` for batch scripts, while `Lld` injects `-flavor <desc>` before stored arguments.

Constructor APIs are `Command::new`, `Command::bat_script`, and `Command::lld`.

Mutation APIs mirror standard command building: `arg`, `args`, `env`, `env_remove`, and `env_clear`.

Inspection and extraction APIs are `get_args` and `take_args`. `take_args` is important for retry paths that remove unsupported arguments and for response-file construction.

`command()` materializes a `std::process::Command`, `output()` executes it, and the `Debug` implementation delegates to the materialized command's formatter.

## Control Flow

Callers build a wrapper by selecting a program kind, append args and environment mutations, and eventually call `command()` or `output()`. `command()` first creates the right process command for the program kind, then appends stored args, applies environment additions, applies removals, and finally applies environment clearing if requested.

`very_likely_to_exceed_some_spawn_limit` is platform-specific. Unix sums encoded argument bytes, null terminators, and pointer sizes for stored arguments and explicit environment entries, then compares that estimate with `sysconf(_SC_ARG_MAX)`. Windows estimates command-line length from encoded argument bytes and returns true above a conservative 6 KiB threshold because `cmd.exe` and batch-script forwarding can fail well below the raw `CreateProcess` limit. Other platforms return false.

## Dependencies

The file uses only standard process, ffi, formatting, io, and memory utilities plus `rustc_target::spec::LldFlavor`. Unix builds additionally call `libc::sysconf`.

The wrapper is intentionally independent of the richer linker abstractions; it is the transport object passed back from linker-specific builders.

## Integration Points

`link.rs` receives a `Command` from `linker_with_args`, prints it for `--print link-args`, executes it through `exec_linker`, clones it for response-file fallback, and rewrites its args when retrying without unsupported flags such as `-no-pie`, `-fuse-ld=lld`, or `-static-pie`.

`super::linker::get_linker` and concrete linker implementations populate this wrapper indirectly, then return it through `take_cmd`.

`Program::Lld` integrates with `LldFlavor::desc()` so one `lld` binary can be invoked with the desired flavor.

## Risks

Environment handling does not exactly model all `std::process::Command` edge cases. In particular, the explicit size estimate only counts env vars added through this wrapper, not the inherited process environment unless `env_clear` is used.

The Windows spawn-limit estimate is deliberately rough. It can fall back earlier than necessary or miss cases involving complex quoting, launcher scripts, or environment contribution.

`CmdBatScript` hardcodes `cmd /c`, which is Windows-specific behavior. Callers must select this mode only when appropriate.

`take_args` destructively clears all arguments. Retry paths must rebuild the command completely and preserve argument order.

Debug formatting materializes a fresh `std::process::Command`; its representation is for diagnostics, not a shell-safe command string.

## Test and Build Signals

Build signals are mostly indirect: successful linker execution, accurate `--print link-args`, correct retry behavior after unsupported linker arguments, and successful response-file fallback for long link lines.

Platform-specific validation should cover Unix `ARG_MAX` fallback, Windows batch-script limits, LLD flavor injection, environment removal/clearing, and command cloning before destructive `take_args`.
