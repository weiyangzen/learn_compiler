# Research: sources/rust/src/etc/rust_analyzer_eglot.el

## Purpose
This Emacs Eglot directory-local configuration teaches rust-analyzer how to analyze the Rust compiler checkout. It uses a separate `build-rust-analyzer` directory so editor checks do not block or interfere with normal `x` commands.

## Important APIs/data structures
The file is an Emacs Lisp alist scoped to `rustic-mode`. It sets `eglot-workspace-configuration` with nested `:rust-analyzer` keys for `:check`, `:linkedProjects`, `:rustfmt`, `:procMacro`, `:cargo`, and `:rustc`.

## Control flow
Eglot reads this configuration when opening Rust files in rustic mode. rust-analyzer then runs `python3 x.py check --build-dir build-rust-analyzer --json-output` for checks, runs a similar command with `--compile-time-deps` for build scripts, uses the stage0 proc-macro server, and formats through the rustfmt built in the separate analyzer build directory.

## Dependencies
It depends on Emacs, Eglot, rustic-mode, rust-analyzer, Python 3, `x.py`, the Rust compiler workspace layout, `build-rust-analyzer`, stage0 cargo/rustc artifacts, rustfmt, proc-macro server, and the listed linked Cargo projects.

## Integration points
This file integrates editor LSP behavior with Rust bootstrap. It links the root, codegen backends, library, bootstrap, and rust-analyzer tool projects so rust-analyzer sees the intended multi-crate workspace.

## Risks
The paths are checkout-relative and assume that `x.py` has populated the separate build directory. Missing rustfmt or proc-macro server artifacts will degrade editor features. This config is specific to rustic-mode; plain `rust-mode` users may not receive it.

## Test/build signals
Opening a Rust compiler file in Emacs should start Eglot without configuration errors. Useful signals include successful `x.py check` JSON diagnostics, working proc macros, and rustfmt invocation from `build-rust-analyzer/host/rustfmt/bin/rustfmt`.
