# Research: sources/rust-clippy/clippy_config/src/metadata.rs

## Purpose
This file defines the metadata record used to document and display Clippy configuration options.

## Important APIs/data structures
`ClippyConfiguration` contains `name`, `default`, affected `lints`, documentation text, and optional deprecation reason. It implements `Display`, `to_markdown_paragraph`, and `to_markdown_link`.

## Control flow
Display formatting writes a bullet with documentation and default value when present. Markdown generation strips one leading space from doc lines, emits affected lint links, and creates reference links to the lint-configuration book page.

## Dependencies
It depends on `itertools::Itertools` for joining/formatting and `std::fmt`.

## Integration points
`conf.rs` creates these records from the `define_Conf!` macro, and developer/documentation tooling can render them into Clippy docs.

## Risks
Generated URLs assume the lint configuration page anchor is the config name. Formatting changes can create documentation churn.

## Test/build signals
Signals are successful metadata generation and documentation update checks that compare generated config docs.
