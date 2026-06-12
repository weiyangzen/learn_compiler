# Research: sources/meson/mesonbuild/scripts/run_tool.py

## Purpose
Provides shared asynchronous execution helpers for Meson developer tools such as clang-format, clang-tidy, rustdoc, and target-based tool runners.

## Important APIs/Data Structures
`run_with_buffered_output()` runs one command and buffers output. `_run_workers()` schedules coroutines with a worker-count semaphore and signal cancellation. `all_clike_files()` selects C/C++-like files using include/ignore files or git. `run_clang_tool*()` and `run_tool_on_targets()` are public orchestration helpers.

## Control Flow
File selection reads `.<tool>-include` patterns or `git ls-files`, filters ignored paths and C/C++ suffixes, and excludes the build dir. Worker runners create coroutines for selected files or introspected targets and return the maximum child return code.

## Dependencies
Uses asyncio, Meson `mlog`, compiler suffix maps, `quiet_git`, `join_args`, `determine_worker_count`, and `mtest.complete_all`.

## Integration Points
Imported by tool-specific scripts, notably `rustdoc.py`, and by Meson commands that run external tools over source files or introspection target data.

## Risks
Signal handlers are POSIX-only. Cancellation manually throws into coroutines. Source filtering depends on suffix maps and pattern files. `run_clang_tool_on_sources()` assumes `meson-info/intro-targets.json` exists in cwd.

## Test/Build Signals
Tests should confirm bounded concurrency, buffered non-interleaved output, pattern include/ignore behavior, target introspection reading, and cancellation cleanup. Return code should be the maximum failing worker status.
