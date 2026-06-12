# Research: sources/rust/src/bootstrap/src/core/build_steps/perf.rs

## Purpose
This file implements `x perf` orchestration around `rustc-perf`. It builds or locates a local compiler, prepares a sysroot, optionally builds rustdoc, and dispatches profiling, benchmarking, or comparison commands to the `rustc-perf` collector.

## Important APIs/Data Structures
- `PerfArgs` is the clap parser root with a `PerfCommand` subcommand.
- `PerfCommand` supports `Eprintln`, `Samply`, `Cachegrind`, `Benchmark { id }`, and `Compare`.
- `SharedOpts` carries include/exclude benchmark filters plus selected profiles and scenarios.
- `Profile` and `Scenario` are clap value enums with display names matching rustc-perf expectations.
- `perf(builder, args)` is the public entry point.
- `apply_shared_opts` translates filters into rustc-perf command-line arguments.

## Control Flow
`perf` first ensures the `RustcPerf` tool using the stage0 compiler. It warns when profiling without rustc debuginfo. It selects the top-stage host compiler, builds std for the host, and builds rustdoc if the selected profiles include documentation. It ensures a sysroot, constructs the path to the built `rustc`, creates a temporary `rustc-perf/results` directory, and runs the collector from `src/tools/rustc-perf`. Profiling subcommands invoke `profile_local` with the requested profiler and output directory. Benchmark runs invoke `bench_local` with a database and benchmark ID. Compare invokes `bench_cmp` against the same database.

## Dependencies
The file depends on `Sysroot`, `RustcPerf`, `Rustdoc`, bootstrap `Builder`, debuginfo configuration, executable suffix handling, and command helpers. It assumes `src/tools/rustc-perf` has its benchmark data relative to the working directory.

## Integration Points
It integrates with bootstrap CLI parsing for `x perf`, with compiler/std build steps for the profiled compiler, and with rustc-perf command names and database layout. Shared options must stay compatible with rustc-perf's `--include`, `--exclude`, `--profiles`, and `--scenarios` flags.

## Risks
Profiling output is less useful without rustc debuginfo, but the command still runs. The results database is placed under a tempdir, so repeated comparisons depend on using the same tempdir state. Rustdoc must be built when doc profiles are selected or doc benchmarks may fail. External profilers such as `samply` or Cachegrind must be installed for those modes.

## Test/Build Signals
Signals include `x perf benchmark <id>`, `x perf compare <base> <modified>`, and profiling commands such as `x perf samply`. Command failures from rustc-perf, missing profiler executables, missing benchmarks, or missing results database entries are the main validation feedback.
