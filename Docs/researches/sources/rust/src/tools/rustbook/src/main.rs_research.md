# Research: sources/rust/src/tools/rustbook/src/main.rs

## Purpose

Implements the `rustbook` CLI, a Rust-tree wrapper around mdBook with Rust-specific preprocessors and testing options.

## Important APIs and Data Structures

Important APIs are `main`, `build`, `test`, `get_book_dir`, `load_book`, `parse_library_paths`, and `handle_error`. Data structures come from Clap `Command`/`ArgMatches` and `mdbook_driver::MDBook` configuration.

## Control Flow

`main` configures tracing from `MDBOOK_LOG`, defines `build` and `test` subcommands, parses arguments, and dispatches. `build` loads a book with optional destination, language, and Rust root, then builds. `test` loads a book, parses comma-separated library paths, and runs mdBook tests. `load_book` adjusts HTML output config and registers preprocessors only when corresponding config keys exist.

## Dependencies

Depends on `clap`, `mdbook-driver`, `mdbook-i18n-helpers`, `mdbook-spec`, `mdbook-trpl`, `tracing-subscriber`, and standard path/environment APIs.

## Integration Points

Integrated into Rust documentation build workflows where the standard mdBook binary needs Rust-specific preprocessors for TRPL notes/listings/figures or reference spec processing.

## Risks

Risks include panics on config `set(...).unwrap()`, preprocessor replacement warnings noted in comments, close option names `--lang` and `--library-path`, and path handling based on current working directory.

## Test and Build Signals

Signals are successful `rustbook build` for books with configured preprocessors, `rustbook test -L ...`, and error output chains exiting with code 101 on failure.
