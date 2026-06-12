# Research: sources/rust-clippy/book/book.toml

## Purpose
This is the mdBook configuration for Clippy documentation.

## Important APIs/data structures
It defines book metadata, Rust edition 2024, HTML edit and repository links, MathJax support, site URL, playground settings, and search boosting/expansion options.

## Control flow
mdBook reads this file when building the `book` directory and applies HTML, playground, and search settings.

## Dependencies
It depends on mdBook, the Rust edition setting, GitHub URL templates, and the documentation site path `/rust-clippy/`.

## Integration points
The `remark.yml` workflow builds this book and linkchecks it. Deployed documentation uses these generated HTML settings.

## Risks
Incorrect site or repository URLs produce broken links. Search tuning changes user-facing search ranking. Edition drift can affect doctest or playground behavior.

## Test/build signals
Signals are successful `mdbook build book` and linkcheck in the remark workflow.
