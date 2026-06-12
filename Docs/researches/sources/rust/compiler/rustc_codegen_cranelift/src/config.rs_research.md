# Research: sources/rust/compiler/rustc_codegen_cranelift/src/config.rs

## Purpose
This file parses backend configuration options passed through `-Cllvm-args` and environment variables. It currently controls AOT versus JIT execution and JIT program arguments.

## Important APIs and Data Structures
- `BackendConfig` contains `jit_mode: bool` and `jit_args: Vec<String>`.
- `BackendConfig::from_opts` parses command-line option strings and reads `CG_CLIF_JIT_ARGS`.

## Control Flow
Parsing starts with defaults: AOT mode and JIT args from the environment if present. Environment args are split on spaces. Each backend option is then processed: `-import-instr-limit*` is silently ignored because rust's build system may pass it, `jit-mode` enables JIT, and any other option returns an error string.

## Dependencies
The file depends only on standard environment access and string handling. It is intentionally independent from the heavier codegen modules.

## Integration Points
The backend initialization layer should call `BackendConfig::from_opts` and use the result to select JIT or AOT paths and pass JIT arguments to the executed program. Errors should be surfaced as backend option diagnostics.

## Risks
`CG_CLIF_JIT_ARGS` splitting is simple space splitting and does not support shell-style quoting. Unknown options are rejected except the one rust-build-system compatibility option. Non-Unicode environment values panic.

## Test/Build Signals
Tests should cover default config, `jit-mode`, ignored `-import-instr-limit`, unknown option errors, present/missing environment variables, and non-Unicode environment handling where possible.
