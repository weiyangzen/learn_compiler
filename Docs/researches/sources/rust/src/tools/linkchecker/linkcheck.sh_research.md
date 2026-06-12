# Research: sources/rust/src/tools/linkchecker/linkcheck.sh

## Purpose

Shell helper for book repositories to run the same linkchecker used by rust-lang/rust against installed nightly docs and a freshly built mdBook.

## Important APIs/Data Structures

Options include `-i` iterative mode, `--all`, and `--path`. Variables track sysroot HTML docs, book name/path, cleanup behavior, and whether to check all books.

## Control Flow

The script verifies nightly rust-docs are installed, parses options, optionally cleans work dirs, downloads matching linkchecker source from rust-lang/rust at the nightly commit, builds the book, overlays it into copied sysroot docs, runs cargo linkchecker, and cleans up unless iterative.

## Dependencies

Depends on `rustc +nightly`, `rust-docs`, `mdbook`, `curl`, `cargo`, `grep`, `cut`, and network access to GitHub.

## Integration Points

Provides an external CI integration point for Rust books outside the main repository.

## Risks

Network fetches and nightly component availability are fragile. The script uses `rm -rf linkcheck linkchecker` in the current directory. Newer mdBook behavior is mitigated by setting `MDBOOK_OUTPUT__HTML__INPUT_404`.

## Test/Build Signals

Signals are shell exit status, successful book build, successful cargo run of linkchecker, and printed broken-link diagnostics.
