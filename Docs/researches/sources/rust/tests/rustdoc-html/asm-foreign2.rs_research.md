# Research: sources/rust/tests/rustdoc-html/asm-foreign2.rs

## Purpose
- Rustdoc HTML regression fixture focused on `asm-foreign2`, using source-level directives and item definitions to validate generated documentation markup.
- Scope note: this report is based only on the listed source file `sources/rust/tests/rustdoc-html/asm-foreign2.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 11 source lines.

## Important APIs/Data Structures
- `fn x86`

## Control Flow
- rustdoc test harness compiles this fixture and evaluates 0 inline check directives against generated HTML.

## Dependencies
- `use std::arch::asm;`
- test directive `//@ only-aarch64`
- test directive `//@ has asm_foreign2/fn.x86.html`

## Integration Points
- Integrated with compiletest rustdoc HTML checks using inline `//@`/`// @has`-style directives in or near this file.
- path category `rustdoc-html`
- path category `asm-foreign2.rs`

## Risks
- HTML checks can become stale when rustdoc changes anchors, sidebar structure, CSS class names, or pretty-printed signatures.
- Unsafe or foreign-interface constructs make signatures and generated docs sensitive to ABI and safety rendering rules.

## Test/Build Signals
- contains 2 compiletest/rustdoc directives
- directive `//@ only-aarch64`
- directive `//@ has asm_foreign2/fn.x86.html`
