# Research: sources/meson/mesonbuild/scripts/coverage.py

## Purpose
Generates Meson coverage reports for Ninja builds in text, XML, SonarQube XML, and HTML formats. It coordinates `gcovr`, `lcov`, `genhtml`, and optionally `llvm-cov gcov` so `meson test --coverage` style workflows can materialize reports under the build log directory.

## Important APIs/Data Structures
`coverage(outputs, source_root, subproject_root, build_root, log_dir, use_llvm_cov, gcovr_exe, llvm_cov_exe)` is the core API and returns a process-style exit code. `run(args)` parses CLI flags and validates that `build.ninja` exists. The function tracks generated outputs as `(label, pathlib.Path)` tuples and uses version checks to select supported report modes.

## Control Flow
The script detects coverage tools, loads `.lcovrc` when present, computes gcovr/lcov command fragments, then conditionally emits each requested output. HTML prefers `lcov` plus `genhtml`, falling back to `gcovr`. LLVM coverage creates a shim script for lcov's gcov tool interface.

## Dependencies
Uses `mesonbuild.tooldetect` for tool/version detection and `mesonbuild.mesonlib` for version and platform helpers. External dependencies are `gcovr`, `lcov`, `genhtml`, and optionally `llvm-cov`.

## Integration Points
Called as a Meson internal script from a Ninja build directory. `tooldetect.find_coverage_tools()` supplies related discovery for higher-level Meson setup.

## Risks
Report generation is highly sensitive to external tool versions and path quoting. `subproject_root` filtering differs between gcovr and lcov, and LLVM shim creation must be executable on POSIX. Missing tools can partially fail requested outputs while still generating others.

## Test/Build Signals
A valid test run leaves report files in `meson-logs` and prints file URIs. Failure signals include missing `build.ninja`, nonzero subprocess exits, or explicit messages requiring newer `gcovr` or lcov/genhtml.
