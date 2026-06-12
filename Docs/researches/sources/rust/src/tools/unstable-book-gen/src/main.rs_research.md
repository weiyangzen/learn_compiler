# Research: sources/rust/src/tools/unstable-book-gen/src/main.rs

Purpose

This tool auto-generates missing stub documentation pages for unstable language features, library features, compiler environment variables, and then regenerates the unstable book summary.

Important APIs/Data Structures

- Tidy APIs collect language features, library features, environment variables, existing unstable-book section file names, and unstable feature names.
- `generate_stub_issue`, `generate_stub_no_issue`, and `generate_stub_env_var` fill markdown templates included at compile time.
- `set_to_summary_str` turns sorted names into SUMMARY.md bullet entries.
- `copy_recursive` copies existing source book content into the destination.

Control Flow

`main` requires four paths: `library/`, `compiler/`, `src/`, and destination. It collects language features, filters library features that duplicate language features, collects env vars, creates the destination, generates missing feature/env-var pages into destination subdirectories, copies existing unstable book source content over, and writes `src/SUMMARY.md` based on all discovered sections and unstable features.

Dependencies

It depends heavily on the local `tidy` crate, especially `tidy::features` and `tidy::unstable_book`. Standard dependencies cover sorted sets, environment arguments, filesystem access, and paths.

Integration Points

The tool integrates with the Rust documentation build pipeline for the unstable book. Its output directories correspond to tidy constants such as `LANG_FEATURES_DIR`, `LIB_FEATURES_DIR`, `ENV_VARS_DIR`, and `PATH_STR`.

Risks

The generator copies existing docs after creating missing stubs, so source files can overwrite generated destination files with the same names. File names use hyphenated markdown names while feature lookup uses underscore names; mistakes in normalization would generate wrong links or miss existing pages. It assumes all four positional path arguments are supplied.

Test/Build Signals

Build success requires compatible tidy APIs and included template files. Runtime success creates destination directories, writes stub markdown for missing items, copies source content, and produces a populated `src/SUMMARY.md`.
