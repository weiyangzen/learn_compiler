# Research: sources/rustup/.github/ISSUE_TEMPLATE/wsl_panic.yml

## Purpose

This issue form handles a known WSL panic scenario by warning users about a likely WSL 1/glibc issue before collecting a normal bug report.

## Important APIs and Data Structures

Important fields include the bug label, a long markdown explanation of the WSL 1 glibc 2.31 panic signature, a link to the Microsoft WSL issue, and required problem, steps, rustup version, and installed toolchains fields.

## Control Flow

GitHub renders the warning first, then presents the same core diagnostic textareas used for rustup bug reports. The form still files a `bug` issue if the user proceeds.

## Dependencies

It depends on GitHub issue forms, rustup diagnostic commands, and external WSL context embedded as user-facing guidance.

## Integration Points

The template integrates with support triage by reducing duplicate reports for a known platform bug while preserving an escape hatch for distinct WSL panics.

## Risks

Risks include the WSL guidance becoming stale, affected distribution lists drifting, or users skipping required OS details because this form currently ends after installed toolchains in the listed source.

## Test and Build Signals

Signals are fewer duplicate WSL panic reports and submitted issues containing reproduction and toolchain/version data.
