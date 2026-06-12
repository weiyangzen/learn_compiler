# Research: sources/rust/compiler/rustc_codegen_cranelift/clean_all.sh

## Purpose

`clean_all.sh` removes generated build, distribution, download, target, and rust-fork directories for a fresh cg_clif workspace.

## Important APIs/Data Structures

The script has no functions; its important API is the shell command `rm -rf build dist download target rust` under `#!/bin/sh`.

## Control Flow

Running the script deletes the named directories from the current cg_clif root and exits with the shell status of `rm`.

## Dependencies

Dependencies are a POSIX shell, `rm`, and being executed from the intended repository directory.

## Integration Points

It integrates with `scripts/rustup.sh prepare`, manual cleanup workflows, and any build/test cycle that needs to discard generated artifacts.

## Risks

Risks are destructive deletion if run from the wrong directory or if directory names are repurposed. It does not confirm paths or preserve downloaded repositories.

## Test/Build Signals

Signals are absent `build`, `dist`, `download`, `target`, and `rust` directories after execution, followed by successful regeneration through `./y.sh prepare` and `./y.sh build`.
