# Research: sources/rust/src/librustdoc/doctest.rs

## Purpose
This file orchestrates rustdoc doctesting. It collects doctests from Rust crates, optionally emits extracted doctest JSON, builds runnable test descriptors, runs standalone and merged doctests, compiles/runs generated test binaries, and aggregates unused extern diagnostics.

## Important APIs/data structures
- Module exports: `BuildDocTestBuilder`, `DocTestBuilder`, and `test_markdown`.
- `GlobalTestOptions` stores crate name, crate injection behavior, playground indent mode, and an args-file path shared by doctests.
- `generate_args_file` writes common rustc/doctest compiler args to a temporary file.
- `run` is the crate doctest entry point.
- `run_tests` dispatches merged groups and standalone libtest descriptors.
- `RunnableDocTest`, `ScrapedDocTest`, `DocTestVisitor`, and `MergeableTestKey` define the doctest pipeline data model.
- `CreateRunnableDocTests` groups scraped tests into standalone or mergeable buckets.
- `run_test` compiles generated doctest code, runs it when appropriate, validates `compile_fail`, `should_panic`, and expected error codes, and returns `TestFailure` variants.

## Control flow
`run` builds a rustc interface config with `cfg(doc)` and `cfg(doctest)`, creates a temp directory and args file, parses the crate, enters global context, scrapes crate-level doctest config, collects HIR docs with `HirCollector`, and either serializes JSON via `extracted::ExtractedDocTests` or builds `CreateRunnableDocTests`. `run_tests` first attempts compatible merged doctest groups using `runner::DocTestRunner`; failed auto-merge groups fall back to standalone tests, while explicit merge failure is fatal. Standalone tests are sorted and run through libtest. After running, unused extern reports are intersected across compiling doctests before JSON is emitted.

## Dependencies
The file depends on rustc interface/session/middle/HIR APIs, the `test` harness, temp directories, process spawning, target metadata, rustdoc config, markdown code-block metadata, doctest submodules (`rust`, `make`, `runner`, `markdown`, `extracted`), lint initialization, and `serde_json` for unused extern reporting.

## Integration points
CLI parsing in `config.rs` supplies `RustdocOptions`. Rust-source collection is delegated to `doctest/rust.rs`; markdown standalone processing to `doctest/markdown.rs`; source wrapping to `doctest/make.rs`; merged bundle generation to `doctest/runner.rs`; extracted JSON to `doctest/extracted.rs`. `run_test` invokes the configured rustc/test builder, wrapper chain, runtool, working directory, target suffix, and persistence settings.

## Risks
This file mixes compiler configuration, generated source, process management, and libtest semantics. Merge fallback must preserve behavior for tests that cannot compile together. `run_test` must distinguish compile failures, expected compile failures, missing error codes, run failures, `should_panic`, and `no_run` correctly. Temporary directory cleanup is manual in some failure paths. The unused-extern intersection is only emitted if all compiling doctests report. Path handling is target- and current-directory-sensitive.

## Test/build signals
Signals include the local doctest unit tests in `doctest/tests.rs`, rustdoc UI doctest suites, compile-fail doctests, merged doctest tests, markdown doctest tests, and platform build coverage around process execution and target executable suffixes.
