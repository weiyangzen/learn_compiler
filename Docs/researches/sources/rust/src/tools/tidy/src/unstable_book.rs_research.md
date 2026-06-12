# Research: sources/rust/src/tools/tidy/src/unstable_book.rs

## Purpose

`unstable_book.rs` checks that Unstable Book language and library feature documentation sections correspond to actual unstable features.

## Important APIs and Data Structures

Public path helpers include `unstable_book_path`, `unstable_book_lang_features_path`, and `unstable_book_lib_features_path`. Collection helpers include `collect_unstable_feature_names`, `collect_unstable_book_section_file_names`, and family-specific section collectors. `check` consumes `CollectedFeatures` from `features.rs`.

## Control Flow

`check` separates language features from library-only features, converts unstable feature names from underscores to dashes, reads markdown filenames from `doc/unstable-book/src/{language,library}-features`, and reports documentation sections that no longer correspond to unstable features. `maybe_suggest_dashes` emits a targeted error when a section appears to use underscores instead of dashes.

## Dependencies

It depends on `std::fs`, `BTreeSet`, `PathBuf`, tidy diagnostics, and `crate::features::{CollectedFeatures, Features, Status}`.

## Integration Points

`main.rs` runs `features::check` first and passes the resulting `CollectedFeatures` directly into `unstable_book::check`. The module integrates feature metadata with documentation source layout under `src/doc/unstable-book`.

## Risks

The current active checks only report stale documentation sections; the code for listing missing sections is commented out. Filename conventions are important because feature names are normalized with underscore-to-dash replacement.

## Test and Build Signals

`x test tidy` reports Unstable Book sections that do not map to unstable language or library features, including suggestions for dash-separated filenames when applicable.
