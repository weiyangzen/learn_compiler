# Research: sources/rust/src/tools/rustfmt/tests/source/extern.rs

## Purpose
Rustfmt source fixture that preserves a targeted Rust syntax pattern as input for source-to-target formatting comparisons.

## Important APIs/Data Structures
Declared Rust items: `fn c_func`, `fn foo`, `fn bar`, `fn DMR_GetDevice`, `const c_char`, `fn quux`, `type Foo`, `type Bar`, `static ext`, `static mut`, `fn syscall`, `fn freopen`, `const fn`. Macro definitions: `x`. Rustfmt option markers: `normalize_comments: true`. Fixture metrics: 92 lines, 5 comment/doc lines, 6 macro-call occurrences detected.

## Control Flow
named functions include `c_func`, `foo`, `bar`, `DMR_GetDevice`, `quux`, `syscall`, `freopen`.

## Dependencies
extern crates: `foo`, `foo       as bar`, `futures`, `dotenv`, `chrono`, `bar`, `proc_macro2`, `proc_macro`, `serde`, `serde_derive`, `serde_json`; macro calls: `x`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `extern.rs`.

## Risks
comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `normalize_comments: true`.
