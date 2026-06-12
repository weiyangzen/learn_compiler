# Research: sources/rustfmt/ci/src/integration.rs

## Purpose
Implements cloned-repository integration checks for rustfmt by installing local rustfmt, formatting external projects, and ensuring formatting/check/test cycles pass.

## Important APIs/data structures
Main API is `pub fn runner(args: &mut impl Iterator<Item = String>) -> Result<(), String>`. Helpers include `check_fmt_with_all_tests`, `check_fmt_with_lib_tests`, `check_fmt_base`, `show_head`, and generic `run_test`.

## Control flow
`runner` reads an integration name, installs rustfmt from the current checkout in nightly mode, prints the version, clones a selected upstream repository, prints its HEAD, runs cargo tests, runs `cargo fmt --all -v`, rejects warnings/internal errors, runs `cargo fmt --all -- --check`, records check output, and re-runs tests.

## Dependencies
Uses command helpers from `common`, `git`, `cargo`, and a network connection to GitHub repositories. Some integrations set environment variables such as `CFG_DISABLE_CROSS_TESTS`.

## Integration points
Dispatched by `ci/src/main.rs` as `integration <name>`. It validates rustfmt behavior against projects like cargo, crater, bitflags, tempdir, or other `rust-lang/*` repositories.

## Risks
This workflow is network-heavy and mutates cloned working trees. It treats an initial project test failure as a reason to skip formatting checks by returning `Ok(())`, which avoids blaming rustfmt for broken upstreams but reduces signal.

## Test/build signals
Success indicates installed rustfmt formats the selected project without warnings/errors, passes `--check`, and leaves tests passing after formatting.
