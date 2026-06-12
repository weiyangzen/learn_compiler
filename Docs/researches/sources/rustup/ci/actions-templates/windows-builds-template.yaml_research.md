# Research: sources/rustup/ci/actions-templates/windows-builds-template.yaml

## Purpose

This template defines Windows build matrices for PR, main/release, and stable/scheduled workflows across MSVC, GNU, x86_64, i686, and aarch64 targets.

## Important APIs and Data Structures

Important structures are generated `build-windows-*` jobs, static CRT `RUSTFLAGS`, `RUST_MIN_STACK`, mode/target matrix, NASM setup for MSVC, MinGW setup for GNU, `win.rustup.rs` bootstrap, stable toolchain update, cargo check/clippy gates, artifact uploads, PowerShell deploy preparation, and AWS upload steps.

## Control Flow

Generation filters target/job lines per branch class. Runtime flow checks out sources, prepares toolchains and caches, installs the installer for the host architecture, builds via `ci/run.bash`, performs dev-mode checks/lints, uploads release executables, and deploys on protected branch pushes.

## Dependencies

It depends on Windows GitHub runners including ARM, PowerShell, NASM, setup-winlibs, rustup installer hosting, Cargo, clippy, AWS CLI, and repository PowerShell/Bash CI scripts.

## Integration Points

The template integrates with Windows release artifact creation, CI lint coverage for OS-specific code, and release S3 deployment.

## Risks

Risks include external installer availability, MinGW toolchain drift, ARM runner availability, static CRT behavior changes, Windows path quoting issues, and generated duplicate YAML keys.

## Test and Build Signals

Signals include generated `ci.yaml` content, GitHub Actions job results, and the `check` job running `./ci/actions-templates/gen-workflows.sh` followed by `git diff --exit-code`.
