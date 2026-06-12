# Research: sources/rust/tests/ui/runtime/backtrace-debuginfo-aux.rs
## Purpose
This listed file exercises Rust runtime startup, shutdown, panic, stack, signal, and process behavior for `backtrace-debuginfo-aux`. Source comments summarize the scenario as: We emit the wrong location for the caller here when inlined on MSVC. In compiletest terms, the expected behavior is encoded by directives and inline annotations.

## Important APIs/Data Structures
- fn `callback`
- fn `callback_inlined`
- Attributes present: `#[inline(never)]`, `#[cfg_attr(not(target_env = "msvc"), inline(always))]`, `#[cfg_attr(target_env = "msvc", inline(never))]`.

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- The main risk is accidental diagnostic drift: small parser, resolver, or lint changes can require updating expected UI output.

## Test/Build Signals
- Compiletest directives observed: `ignore-auxiliary (used by `./backtrace-debuginfo.rs` to test `file!()`)`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#[inline(never)]`, `#[cfg_attr(not(target_env = "msvc"), inline(always))]`, `#[cfg_attr(target_env = "msvc", inline(never))]`.
- Platform/configuration tokens seen in source: `cfg_attr(not(target_env = "msvc")`, `cfg_attr(target_env = "msvc", inline(never)`.
- Source size: 13 line(s), 460 byte(s), from the listed file only.
