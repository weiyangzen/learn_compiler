# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/tests.rs

## Purpose
This file is the regression and snapshot test suite for rust-analyzer IDE syntax highlighting. It exercises semantic and syntactic highlighting across attributes, macros, lifetimes, keywords, strings, unsafe/const contexts, doc comments, extern crates, crate roots, injected Rust fixtures, operators, module highlighting, rainbow highlighting, range filtering, assembly strings, deprecation modifiers, and known issue regressions.

## Important APIs and Data Structures
The central constant is `HL_CONFIG`, a `HighlightConfig` enabling strings, comments, punctuation, operator specialization, doc comment injection, macro bang highlighting, and default RA fixture behavior. The helpers `check_highlighting_with_config` and `check_highlighting` create fixture analyses and compare rendered HTML against `expect_file!` snapshots. Benchmark tests call `analysis.highlight` directly and count `HlTag::Symbol` values, mostly for `SymbolKind::Struct`, `Function`, or `Method`.

## Control Flow
Each test builds an annotated rust-analyzer fixture, obtains an `Analysis` and `FileId` through `fixture::file`, invokes either `highlight_as_html_with_config` or `highlight`, and checks snapshots or stable counts. Slow tests are guarded by `skip_slow_tests`. The performance guard `syntax_highlighting_not_quadratic` samples increasing synthetic fixtures through `AssertLinear`.

## Dependencies
The file depends on `expect-test` snapshots, `ide_db` symbol kinds and fixture config, `span::Edition`, and test utilities such as `bench_fixture`, `bench`, `AssertLinear`, and `skip_slow_tests`. It indirectly validates the syntax-highlighting implementation in the surrounding `syntax_highlighting` module and the fixture loader's support for minicore, proc macro fixtures, multiple files, and crate metadata.

## Integration Points
These tests are integrated with rust-analyzer's IDE analysis API through `highlight`, `highlight_as_html_with_config`, and fixture annotations. Snapshot files under `test_data` are part of the contract; changes to highlighting tags, modifiers, injected ranges, or HTML formatting surface here. Proc macro and minicore fixture lines also exercise integration with expansion, name resolution, and standard-library shims.

## Risks
The suite is broad and snapshot-heavy, so legitimate highlighting changes can cause large HTML diffs. Because many tests mix semantic resolution, macro expansion, doc injection, and fixture metadata, failures may originate outside the highlighter. Benchmark hash counts are intentionally coarse; they detect major regressions but do not explain individual highlight drift.

## Test/Build Signals
The file itself is test code. Useful signals are `cargo test -p ide syntax_highlighting`, snapshot diffs from `expect-test`, and the slow benchmark tests when slow tests are enabled. The expected counts in benchmark tests provide stability checks for large fixtures.
