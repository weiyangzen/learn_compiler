# Research: sources/meson/mesonbuild/scripts/clangformat.py

## Purpose

This file implements Meson's helper for running `clang-format` over source files. It supports normal in-place formatting and check-only mode, including special handling for older clang-format versions that do not support modern dry-run error reporting.

## Important APIs/Data Structures

- `run_clang_format(fname, exelist, options, cformat_ver)` is the async per-file worker used by Meson's clang tool runner.
- `run(args)` parses `--check`, `--color`, `sourcedir`, and `builddir`, detects clang-format, optionally obtains its version, and invokes `run_clang_tool()`.
- It relies on `detect_clangformat()`, `run_with_buffered_output()`, `run_clang_tool()`, `ExternalProgram.get_version()`, and `version_compare()`.

## Control Flow

`run()` parses CLI arguments and resolves source/build directories. It detects the executable list for clang-format and returns failure if detection fails. In check mode it creates an `ExternalProgram` around the detected command and reads the version.

For each file, `run_clang_format()` chooses one of two check strategies. With clang-format 10 or newer it appends `--dry-run --Werror` and optional color arguments. With older versions it snapshots file bytes before formatting. It then runs clang-format with `-style=file -i`, compares modification times, reports reformatted files, and restores old bytes plus returns `1` for old-version check mode.

## Dependencies

The file depends on `argparse`, `Path`, `sys`, typing, Meson's `.run_tool` helpers, `tooldetect.detect_clangformat`, `mesonlib.version_compare`, and `programs.ExternalProgram`.

## Integration Points

This script is an internal Meson tool command used by developer tooling targets or CLI plumbing. It shares source enumeration and ignore behavior with `run_clang_tool()` and uses Meson's tool detection abstraction rather than calling `clang-format` by name directly.

## Risks

- Older clang-format check mode modifies then restores files, so crashes or interrupted runs can leave files changed.
- Modification-time comparison can miss changes on filesystems with coarse timestamp resolution or unusual behavior.
- Version detection assumes `clang-format --version` yields a parseable version string.
- The failure message formats an empty/false `exelist` even when detection returns no executable.

## Test/Build Signals

Useful signals include running the helper in formatting and `--check` modes with clang-format versions below and above 10, checking color behavior for TTY and non-TTY stdout, verifying ignored/build-generated files are skipped through `run_clang_tool()`, and confirming check mode returns nonzero when a file would be reformatted.
