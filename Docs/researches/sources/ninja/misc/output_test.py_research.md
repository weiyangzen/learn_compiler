# Research: sources/ninja/misc/output_test.py

## Purpose

`output_test.py` is an end-to-end unittest suite for Ninja command-line output behavior. It validates terminal status rendering, color stripping, error messages and exit codes, tool output, explain output, dyndep diagnostics, depfile directory creation, and interrupt handling.

## Important APIs/Data Structures

- `remove_non_visible_lines()` filters smart-terminal carriage-return updates to the final visible lines.
- `BuildDir` creates a temporary build directory, writes `build.ninja`, and runs `./ninja` either through a pseudo-terminal via `script` or through a pipe.
- Top-level `run()` wraps `BuildDir` for one-shot tests.
- `Output` is a POSIX-only `unittest.TestCase` containing exact output assertions.
- `default_env` strips `NINJA_STATUS` and `CLICOLOR_FORCE` and controls `TERM`.

## Control Flow

Tests generate small manifests inline, run Ninja with selected flags, and compare stdout or cooked error output to exact expected strings. `BuildDir.run()` uses `script` to simulate a smart terminal unless `pipe=True`; this allows tests to distinguish status updates overwritten by carriage returns from final output. Error tests use `_test_expected_error()` to capture `CalledProcessError`, verify cooked output, and optionally check process exit codes.

## Dependencies

The suite depends on Python `unittest`, `subprocess`, `tempfile`, `platform`, `signal`, `time`, `re`, and the external `script` utility on non-Darwin POSIX systems. It assumes a built `./ninja` binary and standard shell tools such as `printf`, `cat`, `touch`, `cp`, and `sleep`.

## Integration Points

This file tests user-visible behavior of the Ninja executable rather than internal APIs. It touches status printer behavior, command failure reporting, ANSI color handling, `-t inputs`, `-t multi-inputs`, `-t compdb-targets`, `-t recompact`, `-t restat`, depfile handling in build execution, explain mode, dyndep loading, console pool scheduling, and signal handling.

## Risks

The tests are intentionally exact about output text, escape codes, and line ordering, so legitimate UI changes require coordinated updates. Some cases are timing-sensitive (`sleep`, interrupts, parallel dyndep commands). The suite is skipped on Windows, leaving separate coverage needed there. The pseudo-terminal path depends on `script` behavior, which varies slightly by platform.

## Test/Build Signals

Run `python3 sources/ninja/misc/output_test.py` after building `./ninja` on POSIX. Passing signals include correct smart-terminal cooking, no unexpected stderr for successful commands, expected failure exit codes including 130 for interrupts, stable tool output formatting, and successful no-op `recompact`/`restat` without existing logs.
