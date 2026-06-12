# Research: sources/rust/src/tools/coverage-dump/src/main.rs

## Purpose

Defines the `coverage-dump` CLI entry point, including the normal LLVM IR dump mode and a small `--demangle` helper mode.

## Important APIs/Data Structures

Modules are `covfun`, `covmap`, `llvm_utils`, `parser`, and `prf_names`. `main` handles argument mode selection; `demangle` reads stdin and prints alternate-form rustc demangled symbols line by line.

## Control Flow

Normal mode reads the LLVM IR file path from argv, loads the file into a string, creates filename tables, creates function-name tables, and dumps covfun mappings. `--demangle` bypasses IR parsing entirely.

## Dependencies

Depends on `anyhow`, `std::fs`, `std::env`, and `rustc_demangle` plus the local parser modules.

## Integration Points

Used as a support tool for compiler coverage tests. It composes all coverage-dump modules and exposes their behavior as command-line text output.

## Risks

It indexes `args[1..]` directly for `--demangle`; an empty argument list is safe for slicing but normal mode needs an explicit file path. All output is stdout text, so downstream tests may be sensitive to formatting.

## Test/Build Signals

Build signals include successful tool compilation with its module dependencies. Runtime tests should exercise missing path errors, normal dump mode, and `--demangle` stdin behavior.
