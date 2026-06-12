# Research: sources/rust/compiler/rustc_codegen_cranelift/build_system/usage.txt

## Purpose

`usage.txt` is the command-line help text embedded by the build-system binary.

## Important APIs/Data Structures

The file documents commands `prepare`, `build`, `test`, `abi-cafe`, `bench`, and `check-todo`, options such as `--sysroot`, `--out-dir`, `--download-dir`, `--no-unstable-features`, `--panic-unwind-support`, `--frozen`, `--skip-test`, and `--use-backend`, plus requirements for rustup, git, and hyperfine.

## Control Flow

`main.rs` prints this file when no command is supplied or when argument parsing fails. The text itself has no executable control flow.

## Dependencies

Dependencies are `include_str!("usage.txt")` in `main.rs` and the actual option support implemented by the parser.

## Integration Points

It integrates user-facing documentation with the build-system command dispatcher and should remain synchronized with parser behavior and prerequisites.

## Risks

Risks are documentation drift, especially for hidden or newly added flags, changed sysroot behavior, or prerequisite changes. Incorrect help can cause users to run unsupported command combinations.

## Test/Build Signals

Signals are `./y.sh` or invalid invocations printing accurate help, and every documented option being accepted by `main.rs`.
