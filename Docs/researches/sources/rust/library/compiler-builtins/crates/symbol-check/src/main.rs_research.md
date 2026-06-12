# Research: sources/rust/library/compiler-builtins/crates/symbol-check/src/main.rs

## Purpose

This binary checks archives, objects, and built compiler-builtins artifacts for duplicate global symbols, unresolved core references, executable-stack indicators, and public visibility leaks.

## Important APIs/Data Structures

Important APIs are CLI handling in `main`, `check_paths`, `exec_cargo_with_args`, verification functions `verify_no_duplicates`, `verify_core_symbols`, `verify_hidden_visibility`, `verify_no_exec_stack`, ELF helper `check_elf_exe_stack`, and wrapper `BinFile`. `SymInfo` captures symbol metadata from the `object` crate.

## Control Flow

`main` parses `--build-and-check` or `--check`. Build-and-check invokes Cargo with JSON output, filters artifact paths matching compiler-builtins-related libraries, then checks each path. Direct check parses supplied paths. Each binary is parsed as an archive or object, symbols are scanned for duplicates/core refs/visibility, and ELF sections or program headers are scanned for executable-stack requirements.

## Dependencies

Dependencies are `getopts`, `object`, `regex`, `serde_json`, std process/filesystem APIs, Cargo JSON message format, and target object-format conventions.

## Integration Points

The tool is a CI gate for compiler-builtins link hygiene. It also provides focused diagnostics through integration tests and direct local invocations.

## Risks

Object-format assumptions are the main risk. Some formats have weak or missing visibility/stack metadata, PE symbol tables are treated specially, and ELF `.note.GNU-stack` rules vary by target. Cargo JSON schema drift would affect artifact collection.

## Test/Build Signals

Integration tests build duplicate, core-reference, visibility, and executable-stack fixtures. CI build-and-check runs provide real archive coverage.
