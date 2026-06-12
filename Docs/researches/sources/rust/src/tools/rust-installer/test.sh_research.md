# Research: sources/rust/src/tools/rust-installer/test.sh

## Purpose

End-to-end shell test suite for rust-installer generation, installation, uninstallation, combination, component selection, docdir handling, logging, and compression options.

## Important APIs and Data Structures

Defines test harness helpers such as `pre`, `try`, `expect_fail`, `expect_output_ok`, `expect_output_fail`, `expect_not_output_ok`, and `runtest`. Test cases are shell functions using shared `TEST_DIR`, `WORK_DIR`, `OUT_DIR`, and `PREFIX_DIR`.

## Control Flow

The harness resets temporary directories for each test, runs wrappers like `gen-installer.sh`, `combine-installers.sh`, and `make-tarballs.sh`, invokes generated `install.sh` scripts with different flags, and asserts filesystem state or expected output/failure.

## Dependencies

Depends on Bash, filesystem tools, generated Rust installer binaries through wrapper scripts, fixture image directories, `TMP_DIR`, `$CARGO`, and platform behavior detected through `uname`.

## Integration Points

Integrated as the primary behavioral regression suite for the rust-installer crate. It exercises the shell template and Rust modules together rather than in isolation.

## Risks

Risks include long runtime, reliance on shell quoting and temporary directories, platform conditionals that skip chmod tests on Windows, and potential accidental use of real paths if `TMP_DIR` is wrong.

## Test and Build Signals

The success signal is the final `TOTAL SUCCESS!` message. Individual tests cover basic install/uninstall, overlays, bulk dirs, multiple components, combined packages, invalid components, `--without`, logging, `CDPATH`, docdir, and compression-format parsing.
