# Research: sources/rust/src/tools/rustfmt/.github/workflows/windows.yml

## Purpose

Defines rustfmt Windows build and test CI across GNU/MSVC and 32/64-bit targets.

## Important APIs and Data Structures

The workflow triggers on push to `main` and pull requests. The matrix includes four Windows targets and stable/nightly release channels, with `CFG_RELEASE_CHANNEL` exported.

## Control Flow

The job disables Git autocrlf, checks out sources, installs rustup through `win.rustup.rs`, adds the matrix target, conditionally adds MinGW paths for GNU targets, then runs `ci\build_and_test.bat` under `cmd`.

## Dependencies

Depends on Windows GitHub runners, PowerShell, rustup-init.exe, target toolchains, MSYS2 MinGW directories, and rustfmt's Windows CI batch script.

## Integration Points

Integrated as the Windows platform validation workflow for rustfmt.

## Risks

Risks include conditional expressions referencing `matrix.channel` even though the matrix key is `cfg_release_channel`, line-ending sensitivity, runner image changes, and Windows shell/path differences.

## Test and Build Signals

Signals are passing build/test steps for each target/channel combination and no line-ending-related test failures after disabling autocrlf.
