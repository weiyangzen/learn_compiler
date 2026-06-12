# Research: sources/rust/src/tools/clippy/clippy_dummy/build.rs

## Purpose
This build script intentionally stops compilation of the dummy Clippy crate and prints guidance to install Clippy through rustup.

## Important APIs/Data Structures
`main` calls `foo`, falls back to plain `eprintln!` if colored output fails, and exits with status 1. `foo` returns `term::Result<()>` and uses `term::stderr`, `Attr::Bold`, and colors `RED`, `GREEN`, and `WHITE`.

## Control Flow
The script first tries colored terminal output: bold red `error`, white explanatory text, bold green `help`, and a bold command. It resets terminal attributes before returning. Regardless of output success, `main` calls `std::process::exit(1)`.

## Dependencies
It depends on the `term` crate declared in `Cargo.toml` and standard output/process macros.

## Integration Points
Cargo runs this script before compiling `clippy_dummy/src/main.rs`, ensuring the user sees the install guidance before the intentionally broken binary matters.

## Risks
Terminal color support may be unavailable, but there is a plain fallback. Because it always exits with failure, this crate cannot participate in normal build/test flows unless explicitly expected to fail.

## Test/Build Signals
The correct signal is a failed build containing "Clippy is no longer available via crates.io" and "rustup component add clippy". Tests can invoke the build script as a process and assert exit code 1.
