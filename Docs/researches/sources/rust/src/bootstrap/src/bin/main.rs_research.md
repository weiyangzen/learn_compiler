# Research: sources/rust/src/bootstrap/src/bin/main.rs

## Purpose
This is the Rust bootstrap binary entrypoint. It parses flags/configuration, enforces build-directory locking, runs the selected bootstrap command, emits configuration-change guidance, and finalizes tracing artifacts.

## Important APIs/Data Structures
Important functions are `main`, `is_tracing_enabled`, and `check_version`. It uses `Build`, `Config`, `Flags`, `Subcommand`, `ChangeId`, `CONFIG_CHANGE_HISTORY`, `find_recent_config_change_ids`, and `human_readable_changes` from the bootstrap crate.

## Control Flow
`main` optionally initializes tracing, parses CLI flags, parses config, acquires an output-directory lock unless bypassed, checks config change-id warnings, suggests setup if no config exists, creates `Build`, and calls `build.build()`. After the build it repeats important warnings, checks for an old pre-commit hook, sorts bootstrap shim dump files for determinism, and writes tracing summaries when enabled.

## Dependencies
The file uses standard library filesystem, I/O, locking, environment, terminal detection, process ID, and timing APIs. Windows tracing symlink behavior uses junctions through cfg-specific helper definitions.

## Integration Points
It is invoked by `bootstrap.py` after the Python stage builds it. It consumes config parsed from bootstrap TOML, creates the central `Build` object, and connects to optional tracing infrastructure through the `tracing` feature.

## Risks
Lock-file handling must avoid stale or corrupt PID states. Config change warnings depend on persistent `.last-warned-change-id` state. Sorting shim dumps modifies generated diagnostic files and assumes they already exist when requested.

## Test/Build Signals
Signals include successful `x.py` command execution, correct lock behavior under concurrent runs, config change-id warning output, setup warnings when no `bootstrap.toml` exists, and tracing output under `BOOTSTRAP_TRACING`.
