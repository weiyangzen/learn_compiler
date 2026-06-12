# Research: sources/rust/src/bootstrap/defaults/bootstrap.compiler.toml

## Purpose
This default profile targets compiler contributors who are not modifying codegen or LLVM. It favors diagnostics, incremental rebuilds, and a compiler-development workflow.

## Important APIs/Data Structures
The `[build]` table enables `compiler-docs`. The `[rust]` table enables `debug-logging`, `debug-assertions`, `incremental`, `backtrace-on-ice`, `frame-pointers`, disables compiler LTO with `lto = "off"`, sets `debuginfo-level = "line-tables-only"`, and sets `download-rustc = false`. The `[llvm]` table sets `assertions = false` and `download-ci-llvm = true`.

## Control Flow
`bootstrap.py` appends this file to user configuration when `profile = "compiler"` is selected, allowing earlier user settings to take precedence.

## Dependencies
It depends on bootstrap's TOML config schema and profile selection mechanism.

## Integration Points
The profile influences compiler builds, docs, rustc logging, assertions, debuginfo, LTO, frame pointers, and LLVM download behavior.

## Risks
These defaults are workflow-specific. Enabling debug assertions and frame pointers affects performance; downloading CI LLVM is inappropriate when modifying LLVM. The comment notes LLVM assertions conflict with some alt-build workflows.

## Test/Build Signals
Signals include successful `x.py setup`/profile selection, compiler builds with debug assertions/logging, and CI LLVM download behavior. Unexpected performance or missing LLVM changes can indicate a profile mismatch.
