# Research: sources/rustc_codegen_gcc/build_system/src/main.rs

## Purpose
This is the top-level executable for the Rust rewrite of the `rustc_codegen_gcc` build system. It maps subcommands to modules, prints usage, and normalizes backtrace behavior.

## Important APIs/Data Structures
`BUILD_DIR` names the build artifact directory. `Command` enumerates supported subcommands: cargo, rustc, clean, prepare, build, test, info, clone-gcc, fmt, fuzz, and abi-test. The `arg_error!` macro prints an error plus usage and exits.

## Control Flow
`main()` sets `RUST_BACKTRACE=1` when unset, inspects the first CLI argument, maps it to `Command`, handles `--help`, rejects unknown flags or commands, then dispatches to the corresponding module's `run()` function. Any returned error is printed as `Command failed to run: ...` and exits with status 1.

## Dependencies
It declares the build-system modules, including modules not in this work item such as `build`, `clean`, `clone_gcc`, and `abi_test`. It depends only on `std::env` and `std::process` directly.

## Integration Points
All build-system commands enter through this dispatcher. `rust_tools` uses assumptions about the installed executable path (`build_system/target/release/y`) that originate in this binary's role as the `y` wrapper.

## Risks
Subcommand names and help text must stay synchronized with module availability. Adding a command requires edits to the enum, parser, dispatch match, and usage text. Backtrace mutation uses `unsafe env::set_var` on the current Rust version.

## Test/Build Signals
Running without arguments or with `--help` prints usage. Unknown commands and flags exit with status 1. A dispatched module's successful return yields status 0.
