# Research: sources/rust/src/tools/rustfmt/.github/workflows/rustdoc_check.yml

## Purpose

Defines a rustfmt documentation build check with strict rustdoc warning settings.

## Important APIs and Data Structures

The workflow triggers on pushes to `main` and pull requests. A single Ubuntu job installs rustup/target and runs `cargo doc` with `RUSTDOCFLAGS` enabling private items, index page, type layout, link-to-definition, unstable options, and `-Dwarnings`.

## Control Flow

Actions checks out the repository, installs rustup without a default toolchain, adds `x86_64-unknown-linux-gnu`, then documents `rustfmt-nightly` and `rustfmt-config_proc_macro` without dependencies and with skipped rustdoc fingerprinting.

## Dependencies

Depends on GitHub Actions, rustup, Cargo nightly support for `-Zskip-rustdoc-fingerprint`, and rustdoc unstable flags.

## Integration Points

Integrated with rustfmt CI to prevent documentation warnings or broken rustdoc-only configurations.

## Risks

Risks include unstable rustdoc flag changes, nightly-only Cargo flag behavior, and documentation warnings becoming hard CI failures.

## Test and Build Signals

Signals are successful `cargo doc` completion with no warnings under the specified `RUSTDOCFLAGS`.
