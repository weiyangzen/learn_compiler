# Research: sources/rust/src/librustdoc/doctest/markdown.rs

## Purpose
This file runs doctests from standalone Markdown inputs. It reads Markdown content, collects Rust code blocks with heading-derived names, builds runnable doctests, and delegates execution to the shared doctest runner.

## Important APIs/data structures
- `MdCollector` implements `DocTestVisitor` and stores collected `ScrapedDocTest`s, current heading path, and file name.
- `test(input, options, dcx)` is the public entry point for Markdown doctesting.

## Control flow
`test` reads either a file input or string input, derives a crate-like name from the input stem, creates a temporary args file through `generate_args_file`, and builds `GlobalTestOptions` with `no_crate_inject: true`. `MdCollector` tracks headings as a sanitized path, replacing invalid identifier characters and filling skipped heading levels with `_`. `find_testable_code` visits code blocks and headers, then the collected tests are passed into `CreateRunnableDocTests` and finally `doctest::run_tests`.

## Dependencies
The file depends on filesystem reading, tempfile creation, rustc `Input` and `FileName` helpers, rustdoc `Options`, markdown parsing helpers (`find_testable_code`, `ErrorCodes`, `LangString`, `MdRelLine`), and shared doctest data structures from `doctest.rs`.

## Integration points
`config::markdown_input` identifies Markdown inputs; rustdoc's top-level flow can then route to `test_markdown` re-exported from `doctest.rs`. The actual wrapping, merging, and execution all reuse the crate doctest machinery.

## Risks
Heading-derived names are sanitized and hierarchical, so changes affect test names and filtering. Markdown input uses a synthetic crate name and disables crate injection, which differs from Rust crate doctests. Without a rustc `Session`, file name construction uses an empty path mapping for real filenames.

## Test/build signals
There are no local tests in this file. Coverage comes from markdown doctest suites and shared doctest runner tests that validate collected code blocks behave like regular doctests.
