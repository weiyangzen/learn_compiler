# Research: sources/rust/src/tools/rustdoc-gui-test/src/main.rs

## Purpose

Builds rustdoc GUI test crates and invokes the JavaScript browser UI test runner against the generated documentation.

## Important APIs and Data Structures

Important APIs are `find_librs` and `main`. It uses `Config`, `build_helper::npm::install`, `build_helper::util::try_run`, and `compiletest::rustdoc_gui_test::RustdocGuiTestProps`.

## Control Flow

`main` parses config, iterates subdirectories of `tests/rustdoc-gui/src`, runs `cargo doc` for each using configured rustdoc/rustc and optional per-test flags from `lib.rs`, installs browser-ui-test dependencies with yarn, then runs node with browser-ui-test arguments, either over the whole test folder or selected `.goml` files.

## Dependencies

Depends on node, yarn, Cargo, rustdoc/rustc environment paths, `walkdir`, build-helper npm support, and compiletest metadata parsing.

## Integration Points

Integrated with Rust's rustdoc GUI tests and generated docs under the configured output directory. It passes `DOC_PATH` to browser-ui-test and enables file access for local docs.

## Risks

Risks include panics on directory reads or failed documentation builds, dependency installation failures, path assumptions about the Rust source tree, and browser test arguments being forwarded unchecked.

## Test and Build Signals

Signals are successful `cargo doc` for every GUI source crate, successful npm/yarn install, and browser-ui-test compact output returning zero.
