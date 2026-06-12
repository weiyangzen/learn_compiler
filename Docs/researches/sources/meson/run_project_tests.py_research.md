# Research: sources/meson/run_project_tests.py

## Purpose
Project-test orchestrator for Meson. It discovers test-case directories, expands test.json matrices, configures/builds/tests/installs each case against the selected backend, validates expected output and installed files, and reports parallel progress for CI and local developers.

Source size: 68397 bytes. Parent fixture/directory: `sources/meson`.

## Important APIs/Data Structures
- BuildStep enum models configure/build/test/install/clean/validate phases.
- TestResult stores phase output, timing, CI-command expansions, and failure text.
- InstalledFile converts test.json install expectations into platform-specific installed paths.
- TestDef carries one runnable test instance, environment, expected stdout, install expectations, skip metadata, and cleanup rules.
- TestCategory groups test directories by category and skip/use-tmpdir policy.
- TestRunFuture and LogRunFuture wrap concurrent execution and deferred log collection.

## Control Flow
- main parses backend, worker, failfast, cross/native-file, and --only options, then initializes compilers/tools/symlinks before gathering categories.
- gather_tests and load_test_json turn test directories and test.json matrices into sorted TestDef instances.
- run_tests/_run_tests schedule cases through ProcessPoolExecutor/ThreadPoolExecutor, track status, and honor failfast/stop signals.
- run_test/_run_test creates deterministic build dirs, runs Meson configure, invokes backend build/test/install/clean, validates output/install data, records logs, and cleans transient files.

## Dependencies
- Imports Meson internals: build, environment, compilers, mesonlib, mlog, mtest, coredata, options, modules.python.
- Imports helper APIs from run_tests.py for backend guessing, configure invocation, backend commands, skip parsing, and fake options.
- Uses pathlib/tempfile/subprocess/json/xml/concurrent.futures plus optional lxml for JUnit/log validation.

## Integration Points
- Called by run_tests.py and run_single_test.py.
- Consumes sources/meson/test cases/** fixtures and their test.json files.
- Produces build directories, logs, CI-folded includes, install validation, and terminal summaries expected by Meson CI.

## Risks
- Heavy global state for backend commands, compiler maps, colorization, stop flags, and worker state can leak between in-process tests if caches are not cleared.
- Platform-specific install-name rewriting, compiler detection, and backend target naming are fragile around Windows, Cygwin, macOS, Visual Studio, Xcode, and cross builds.
- Parallel scheduling plus failfast/interrupt handling can leave logs or build dirs behind if cleanup paths regress.

## Test/Build Signals
- Primary signal is successful execution of `python run_project_tests.py` or the encompassing `python run_tests.py`.
- Per-case signals include configure/build/test/install/clean return codes, stdout expectations from test.json, install manifest checks, and Meson log inclusion on failure.
