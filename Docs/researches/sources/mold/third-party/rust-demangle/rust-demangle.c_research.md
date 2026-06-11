# Research: sources/mold/third-party/rust-demangle/rust-demangle.c

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/rust-demangle/rust-demangle.c`
Purpose: C implementation of a Rust symbol demangler supporting legacy (`_ZN...`) and v0 (`_R...`) mangling, with callback-based streaming output and heap-allocated string output.

Important symbols/configuration: `rust_demangler` carries parser state, output callback, mode flags, version, and lifetime depth; parsing helpers cover base-62 integers, identifiers, backrefs, const payloads, punycode, lifetimes, paths, types, and trait objects; public APIs are `rust_demangle_with_callback` and `rust_demangle`.

Dependencies/integration: depends only on `rust-demangle.h` and libc; Rust test harness compiles this C file and compares its output against `rustc-demangle`.

Risks/study notes: recursion depth and output-size limiting are notably absent, and tests mark some stack-overflow/size-limit cases as unsupported; many error paths rely on `errored` state rather than structured recovery, so malformed-symbol handling is a key review area.
