# Research: sources/rust/tests/rustdoc-html/doctest/doctest-crate-attributes-38129.rs

## Purpose

This rustdoc HTML fixture exercises doctest extraction, crate attributes, compile flags, code-block handling, and test execution behavior.

The file `sources/rust/tests/rustdoc-html/doctest/doctest-crate-attributes-38129.rs` is a small Rust crate or auxiliary crate named by `doctest-crate-attributes-38129` with 100 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: This file tests the source-partitioning behavior of rustdoc. / Each test contains some code that should be put into the generated / `fn main` and some attributes should be left outside (except the first / one, which has no attributes). / If the #![recursion_limit] attribute is incorrectly left inside,.

## Important APIs/Data Structures

Public surface under test: `function simple`, `function non_feature_attr`, `function feature_attr`, `function both_attrs`, `function both_attrs_reverse`, `macro recurse`.
Rustdoc-test directives: compile-flags:--test=1.
Representative checks: `//@ compile-flags:--test`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Markdown code fences are extracted into doctest crates; compile flags, run-tool settings, ignore markers, and crate-level attributes determine which snippets compile or run.

## Dependencies

- `//@ compile-flags:--test`
- unstable feature gate `core_intrinsics`
- unstable feature gate `core_intrinsics`
- unstable feature gate `core_intrinsics`

## Integration Points

It integrates with rustdoc's markdown parser, doctest builder, compiletest flags, optional auxiliary binaries/crates, and generated test harness execution.

## Risks

Doctest output is sensitive to markdown parsing, hidden-line handling, crate attributes, edition selection, run-tool arguments, and whether a code block is compiled or ignored.

## Test/Build Signals

Directive mix: `compile-flags:--test` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
