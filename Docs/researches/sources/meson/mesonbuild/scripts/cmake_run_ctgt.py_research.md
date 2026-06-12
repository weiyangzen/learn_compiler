# Research: sources/meson/mesonbuild/scripts/cmake_run_ctgt.py

## Purpose

This file wraps CMake-style custom command execution for Meson's CMake integration. It runs one or more commands in a requested working directory, handles simple output redirection tokens, creates dummy targets when needed, and copies generated original outputs to Meson's expected output paths.

## Important APIs/Data Structures

- `run(argsv)` is the only public entry point.
- CLI options include `--directory`, `--outputs`, `--original-outputs`, and a remainder command list separated by `;;;`.
- Commands are represented internally as a list of argument lists.
- Output copying compares expected output paths with original generated paths.

## Control Flow

`run()` parses arguments, determines whether the invocation is a dummy target case, and validates that expected and original output counts match otherwise. It splits the remainder command stream on `;;;`, strips leftover quotes from each token, and executes each non-empty command in the requested directory.

For each command, it recognizes `>`, `>>`, `&>`, and `&>>` tokens. After such a token, subsequent tokens are concatenated into a capture filename while stdout and optionally stderr are captured. The command is run with `check=True`; captured stdout is written to the capture file under the working directory.

If a dummy target is needed, the expected output is touched. Otherwise the script walks paired expected/original outputs and copies original to expected when expected is missing or original is newer. Missing generated originals are reported but do not directly fail at copy time.

## Dependencies

The file depends on `argparse`, `subprocess`, `shutil`, `sys`, `Path`, and typing.

## Integration Points

This script is used by Meson's CMake subproject/custom-target bridge where CMake's original output naming differs from Meson's expected output naming or where a custom command needs a dummy output. It runs generated command lines from backend rules.

## Risks

- Redirection parsing is intentionally simple and does not implement shell semantics fully.
- Quote stripping removes all double quotes from tokens, which can alter legitimate arguments.
- Missing generated originals print warnings but can still return `0`, possibly deferring failure to the backend.
- `subprocess.run()` is called without a shell, so commands requiring shell features beyond the handled redirections will fail.
- Capture filename construction concatenates all post-redirection tokens without separators.

## Test/Build Signals

Useful signals include CMake custom target integration tests with multiple `;;;` commands, stdout and stdout/stderr redirection, dummy output creation, original-output copying when newer or missing, mismatched output lists returning `1`, command failure returning `1`, and successful downstream build consumption of copied outputs.
