# Research: sources/rust-bindgen/book/book.toml

## Purpose
This is the mdBook configuration for the bindgen user guide.

## Important APIs/data structures
The configuration defines `[book]` metadata with title and description, plus `[output.html]` settings for repository links, edit URLs, and boolean search behavior.

## Control flow
There is no imperative control flow. mdBook reads the TOML file during documentation builds and uses the configured values to render HTML output.

## Dependencies
The file depends on mdBook's `book.toml` schema and GitHub URL conventions for edit links.

## Integration points
Generated documentation links back to `rust-lang/rust-bindgen`, and edit links resolve into the `book/{path}` area of the repository.

## Risks
Incorrect repository or edit URL templates would produce broken documentation links. Search configuration changes can alter user-visible search behavior.

## Test/build signals
The primary signal is a successful `mdbook build book` or equivalent documentation CI job.
