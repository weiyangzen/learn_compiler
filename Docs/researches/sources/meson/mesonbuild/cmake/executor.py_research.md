# Research: sources/meson/mesonbuild/cmake/executor.py

## Purpose

`executor.py` owns CMake executable discovery, version validation, command execution, output capture, and per-invocation caching. It is the process boundary between Meson's Python code and external `cmake`.

## Important APIs/Data Structures

- `CMakeExecutor` encapsulates an external CMake binary for one machine choice.
- Class caches:
  - `class_cmakebin` and `class_cmakevers` cache discovered CMake programs per machine.
  - `class_cmake_cache` caches command results by executable, args, build directory, and environment.
- `find_cmake_binary()` searches Meson's configured/default CMake candidates.
- `check_cmake()` validates `cmake --version` and extracts the version string.
- `set_exec_mode()` toggles whether CMake output is printed and whether stderr trace is captured separately.
- `call()` is the public execution API and returns `(returncode, stdout_or_none, stderr_or_trace_or_none)`.

## Control Flow

Construction discovers CMake once per machine, checks the requested minimum version, and appends `CMAKE_PREFIX_PATH` from Meson options to future calls.

`call()` copies the environment if none is supplied, appends executor-level extra args, and either returns a cached result or dispatches to `_call_impl()`. `_call_impl()` logs the command and chooses quiet capture, merged stdout printing, or split stdout/stderr trace capture based on execution mode.

When trace capture is enabled, `_call_cmout_stderr()` prints stdout from a helper thread while reading stderr line-by-line. It separates CMake trace lines from normal warnings to avoid deadlocks and to preserve raw trace data for the parser.

## Dependencies

- `find_external_program`, `ExternalProgram`, and `NonExistingExternalProgram` for tool discovery.
- `Popen_safe`, `version_compare`, `is_windows`, and `PerMachine` from `mesonlib`.
- `OptionKey('cmake_prefix_path')` for per-machine prefix paths.
- `subprocess`, `Thread`, `re`, and `os`.
- `mlog` for user-facing and debug output.

## Integration Points

- `interpreter.py` uses `CMakeExecutor` to configure CMake subprojects and capture trace output.
- `toolchain.py` uses it for compiler-state probing when CMake compiler tests are skipped.
- CMake dependency lookup code can use `get_cmake_prefix_paths()`, `get_command()`, `version()`, and `machine_choice()`.

## Risks

- Command caching includes the full environment frozenset, which can be large and can reduce cache hits when unrelated environment variables change.
- `_call_cmout_stderr()` trace-line detection is regex based and can misclassify unusual CMake output.
- `version()` and path accessors assume `found()` is true; callers must check before use.
- For printed execution, stdout and stderr handling differs by CMake version and trace mode, so parser behavior depends on `requires_stderr()`.
- Cached "not found" state persists for the process and can hide later PATH changes.

## Test/Build Signals

- Configure logs should show either `Found CMake: <path> (<version>)` or `Found CMake: NO`.
- Minimum-version failures produce warnings and make `found()` false.
- CMake configure failures should preserve stderr or trace data for higher-level error extraction.
- Repeated identical calls should reuse `class_cmake_cache` unless `disable_cache=True`.
