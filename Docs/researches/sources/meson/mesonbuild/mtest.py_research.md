# Research: sources/meson/mesonbuild/mtest.py

## Purpose

This file implements Meson's `meson test` command. It parses test-runner options, loads serialized test metadata from a build directory, optionally rebuilds test prerequisites with Ninja, runs tests concurrently through `asyncio`, parses protocol-specific output, and writes console, text, JSON, and JUnit logs.

## Important APIs/Data Structures

- `add_arguments()` defines the `meson test` CLI, including filtering, suites, wrappers, GDB, repeat, slicing, logging, rebuild, parallelism, and timeout options.
- `TestResult` and `ConsoleUser` model result states and console ownership.
- `TAPParser` parses TAP streams into `Plan`, `Test`, `Error`, `UnknownLine`, `Version`, and `Bailout` events.
- `TestLogger`, `ConsoleLogger`, `TextLogfileBuilder`, `JsonLogfileBuilder`, and `JunitBuilder` are logging backends.
- `TestRun` and subclasses `TestRunExitCode`, `TestRunGTest`, `TestRunTAP`, and `TestRunRust` hold one test execution and implement protocol-specific completion/parsing.
- `TestSubprocess` wraps `asyncio.subprocess.Process` with output collection, timeout handling, cancellation, and process-group killing.
- `SingleTestRunner` builds the concrete command, environment, timeout, wrapper, and `TestRun` object for one test.
- `TestHarness` owns metadata loading, filtering, dependency rebuilds, scheduling, signal handling, result accounting, and log lifecycle.

## Control Flow

`run_with_args()` builds an argument parser and calls `run()`. `run()` validates incompatible options, checks wrapper/GDB executables, loads build data for `vsenv` and backend decisions, then creates `TestHarness`.

`TestHarness.__init__()` prepares Ninja if rebuilds are enabled, loads `meson_test_setup.dat` or `meson_benchmark_setup.dat`, and gathers suites. `doit()` filters tests by suite, setup, explicit names, exclusions, and slice; rebuilds selected dependencies through `rebuild_deps()`; creates repeated `SingleTestRunner` instances; and enters `run_tests()`.

`run_tests()` opens log files and calls `_run_tests()` in an event loop. `_run_tests()` schedules runners with a semaphore, serializes non-parallel tests, installs SIGINT/SIGTERM handlers on non-Windows platforms, cancels running tests on maxfail or repeated Ctrl-C, and calls logger `finish()` methods at the end.

Each `SingleTestRunner` selects a command from serialized test fields, exe wrappers, Mono/JAR/shebang handling, user wrappers, GDB, and extra test args. It creates a subprocess, starts protocol parsing if needed, collects stdout/stderr, waits with timeout/cancel handling, and completes the `TestRun`. `TestHarness.process_test_result()` updates counters and emits logs.

## Dependencies

This file depends on Meson's build and test serialization model (`build`, `TestProtocol`, `TestSerialisation`), coredata version checks, option keys, logging (`mlog`), tool detection, external program lookup, and `mesonlib` helpers for command splitting/joining, Visual Studio environment setup, Wine paths, real path CLI handling, ordered sets, and worker count detection. It also uses `asyncio`, `subprocess`, `pickle`, `json`, `xml.etree.ElementTree`, `signal`, `platform`, `unicodedata`, and filesystem/path modules.

## Integration Points

Backends serialize test and benchmark definitions consumed here. `meson test` and `meson benchmark` CLI paths call this module. Ninja rebuild integration uses `meson-info/intro-targets.json` and prereq targets. Build setups provide wrappers, environment, timeout multipliers, and suite exclusions. CI tooling consumes `.txt`, `.json`, and `.junit.xml` logs in `meson-logs`.

## Risks

- Async subprocess cancellation and process-group killing are platform-sensitive and can leave children running if signal behavior changes.
- Protocol parsing affects final pass/fail semantics for TAP, GTest XML, and Rust tests.
- Test filtering accepts multiple name forms and wildcard patterns; changes can silently omit or over-select tests.
- Rebuild targeting relies on introspection target IDs and filenames matching serialized test dependencies.
- Console output paths differ for verbose, quiet, interactive, direct stdout, and parsed-output tests.
- Environment mutation for sanitizers, Valgrind, Wine, extra paths, and exe wrappers can affect test behavior.

## Test/Build Signals

Useful signals include Meson tests covering `meson test --list`, suite inclusion/exclusion, `--exclude`, explicit test names, `--slice`, `--repeat`, `--maxfail`, quiet/verbose/error-log modes, GDB/wrapper conflicts, timeout handling, TAP/GTest/Rust protocols, JUnit/JSON/text log generation, benchmark mode, cross-built tests with and without exe wrappers, and Ninja rebuild failure behavior. Practical smoke signals are successful `meson setup`, `meson test`, `meson test --no-rebuild`, and test-log inspection in a native build directory.
