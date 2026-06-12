# Research: sources/rust/src/tools/rustdoc-js/tester.js

## Purpose

Runs rustdoc JavaScript search tests by loading generated rustdoc search modules, executing queries, and comparing results or parsed queries against expected JS test files.

## Important APIs and Data Structures

Important functions include `loadContent`, `runSearch`, `runParser`, `runCorrections`, `runChecks`, `loadSearchJS`, `parseOptions`, and `main`. Data structures include expected `EXPECTED`/`PARSED` exports, result tables, parsed query objects, and flattened search result entries.

## Control Flow

The CLI parses doc folder, crate name, resource suffix, revision, and test file/folder options. It loads generated search assets from `static.files` and `search.index`, injects callbacks into `globalThis`, executes search queries, normalizes channel URLs, compares expected fields with order/exactness controls, reports diffs, and exits nonzero on failures.

## Dependencies

Depends on Node.js modules `fs`, `path`, and `util/types`, dynamically compiled test files, and generated rustdoc JS modules that expose `initSearch`, `DocSearch`, `Stringdex`, and `RoaringBitmap`.

## Integration Points

Integrated with rustdoc search test suites. It is the harness that validates generated search indexes and parser behavior from rustdoc output.

## Risks

Risks include dynamic `eval`/`Module._compile`, reliance on generated file naming patterns and modification times, field-shape drift in rustdoc search results, and complex comparison semantics that can obscure first-failure causes.

## Test and Build Signals

Signals are per-file `Testing ... OK` lines and process exit status. Useful targeted checks pass `--test-file`; broader checks pass `--test-folder` with a generated doc folder and crate name.
