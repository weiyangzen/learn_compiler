# Research: sources/rust/src/tools/clippy/clippy_config/src/metadata.rs

## Purpose

`metadata.rs` defines `ClippyConfiguration`, the documentation and metadata record for a single Clippy configuration option. It formats config metadata for display and documentation generation.

## Important APIs and Data Structures

`ClippyConfiguration` contains `name`, `default`, affected `lints`, `doc`, and optional `deprecation_reason`. Implementations include `Display`, `to_markdown_paragraph`, and `to_markdown_link`.

## Control Flow

Metadata records are constructed by the `define_Conf!` macro in `conf.rs`. Formatting methods normalize doc indentation, include default values, create affected-lint links, and generate link reference definitions to the lint configuration book page.

## Dependencies

The file depends on `itertools::Itertools` for joining/formatting iterator output and standard formatting traits.

## Integration Points

Documentation generators and `--explain`/lint documentation paths use this metadata to expose configuration options. The link targets point at Clippy's published lint configuration documentation.

## Risks

URL paths and anchors must stay aligned with generated book output. Formatting changes can affect generated documentation diffs and tests.

## Test and Build Signals

Signals include stable generated markdown for configuration docs, valid lint links, and successful metadata collection in CI.
