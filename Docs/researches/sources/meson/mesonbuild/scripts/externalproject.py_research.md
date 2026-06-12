# Research: sources/meson/mesonbuild/scripts/externalproject.py

## Purpose
Builds and installs an external project with a Make-like command, then writes a depfile and stampfile for Meson/Ninja tracking.

## Important APIs/Data Structures
`ExternalProject` stores command-line options such as source, build, install, log, stamp, depfile, and make command. Key methods are `supports_jobs_flag()`, `build()`, `_run()`, `write_depfile()`, and `write_stampfile()`.

## Control Flow
`run()` parses options, constructs `ExternalProject`, and calls `build()`. The build step probes whether `make --version` supports `-j`, runs the build command, runs install with `DESTDIR`, writes a depfile listing non-hidden source files, then touches the stampfile.

## Dependencies
Uses `Popen_safe`, `split_args`, and `determine_worker_count` from Meson, plus `mlog.ci_fold_file` for CI-friendly log output. External dependency is the configured Make-like tool.

## Integration Points
Used by Meson's `external_project` module or generated build rules to integrate non-Meson sub-builds into Meson's dependency graph.

## Risks
Depfile generation ignores dotfiles and dot directories. Job flag detection is heuristic for GNU Make and waf. Non-verbose mode opens a log file but relies on subprocess output behavior through `Popen_safe`.

## Test/Build Signals
A successful build returns `0`, creates the stamp and depfile, and leaves build/install logs. Tests should cover verbose/non-verbose failure paths, depfile escaping of spaces, and `DESTDIR` propagation.
