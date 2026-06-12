# Research: sources/rust/tests/rustdoc-html/doctest/doctest-runtool.rs

## Purpose

This rustdoc HTML fixture exercises doctest extraction, crate attributes, compile flags, code-block handling, and test execution behavior.

The file `sources/rust/tests/rustdoc-html/doctest/doctest-runtool.rs` is a small Rust crate or auxiliary crate named by `doctest-runtool` with 14 source lines and 6 rustdoc test directives.

Source comments/doc comments identify the local concern as: Tests that the --test-runtool argument works. / assert_eq!(std::env::var("DOCTEST_RUNTOOL_CHECK"), Ok("xyz".to_string()));.

## Important APIs/Data Structures

Public surface under test: `function main`.
Rustdoc-test directives: aux-bin:=1, compile-flags:=4, ignore-cross-compile=1.
Representative checks: `//@ ignore-cross-compile`; `//@ aux-bin: doctest-runtool.rs`; `//@ compile-flags: --test`; `//@ compile-flags: --test-runtool=auxiliary/bin/doctest-runtool`; `//@ compile-flags: --test-runtool-arg=arg1 --test-runtool-arg`; `//@ compile-flags: 'arg2 with space'`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Markdown code fences are extracted into doctest crates; compile flags, run-tool settings, ignore markers, and crate-level attributes determine which snippets compile or run.

A `main` function is present for executable/doctest scenarios, but in rustdoc-html mode the key observable is still the produced documentation or doctest harness behavior.

## Dependencies

- `//@ ignore-cross-compile`
- `//@ aux-bin: doctest-runtool.rs`
- `//@ compile-flags: --test`
- `//@ compile-flags: --test-runtool=auxiliary/bin/doctest-runtool`
- `//@ compile-flags: --test-runtool-arg=arg1 --test-runtool-arg`
- `//@ compile-flags: 'arg2 with space'`

## Integration Points

It integrates with rustdoc's markdown parser, doctest builder, compiletest flags, optional auxiliary binaries/crates, and generated test harness execution.

## Risks

Doctest output is sensitive to markdown parsing, hidden-line handling, crate attributes, edition selection, run-tool arguments, and whether a code block is compiled or ignored.

## Test/Build Signals

Directive mix: `aux-bin:` 1, `compile-flags:` 4, `ignore-cross-compile` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
