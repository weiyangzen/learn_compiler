# Research: sources/rust/src/tools/clippy/book/book.toml

## Purpose

This file configures the Clippy mdBook documentation. It sets book metadata, Rust edition, HTML repository links, playground behavior, MathJax, site URL, and search tuning.

## Important APIs and Data Structures

Important tables are `[book]`, `[rust]`, `[output.html]`, `[output.html.playground]`, and `[output.html.search]`. The config names the authors, language, title, edit URL template, repository URL, and search parameters.

## Control Flow

`mdbook build book` reads this file to render the Clippy book. The remark workflow also runs link checking and mdBook build using this configuration.

## Dependencies

It depends on mdBook's configuration schema, Rust edition 2024 for code examples, the Clippy book source tree, and GitHub URLs for edit/repository links.

## Integration Points

The generated book is part of Clippy documentation and deploy output. Playground configuration affects runnable examples shown to readers.

## Risks

Repository branch names, site URL, and edit URL templates must match deployed documentation layout. Search settings can affect documentation discoverability.

## Test and Build Signals

Signals include successful `mdbook build book`, linkchecker success, functional edit links, and search/playground behavior in generated HTML.
