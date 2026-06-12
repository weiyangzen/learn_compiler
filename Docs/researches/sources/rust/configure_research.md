# Research: sources/rust/configure

## Purpose

`configure` is a POSIX shell wrapper that locates an available Python interpreter and execs `src/bootstrap/configure.py`. It provides a traditional `./configure` entry point for Rust's bootstrap configuration flow.

## Important APIs and Data Structures

- `script="$(dirname "$0")"/src/bootstrap/configure.py` computes the Python script path relative to the wrapper.
- `try()` probes a candidate interpreter with `--version` and, on success, `exec`s it with the bootstrap configure script and original arguments.
- Candidate order is `python3`, `python2.7`, `python27`, `python2`, then a final unconditional `python` exec.

## Control Flow

The script defines `try`, then calls it for each preferred interpreter. For each candidate, it runs `<cmd> --version` with stderr suppressed; a zero exit status replaces the shell process with `<cmd> <script> "$@"`. If no preferred candidate succeeds, it falls back to `exec python <script> "$@"`, letting the shell report failure if `python` is also unavailable.

## Dependencies

The wrapper depends on `/bin/sh`, `dirname`, an installed Python interpreter, and `sources/rust/src/bootstrap/configure.py` existing relative to the wrapper. It forwards all user arguments unchanged.

## Integration Points

This is the user-facing bootstrap configuration entry point for source trees that still support configure-style setup. It integrates with Rust bootstrap by delegating all real option parsing and config generation to `src/bootstrap/configure.py`.

## Risks

Interpreter detection only checks `--version`, not Python feature compatibility. The final `python` fallback is not probed before exec. Paths with unusual shell behavior are mostly quoted, but the computed script path depends on `$0`. Python 2 candidates remain listed, so bootstrap script compatibility determines whether those fallbacks are useful.

## Test and Build Signals

Signals include `./configure --help` reaching bootstrap configure, correct argument forwarding, and expected behavior on hosts with only `python3`. Shellcheck-style review can catch quoting regressions, while bootstrap CI verifies that generated configuration remains valid.
