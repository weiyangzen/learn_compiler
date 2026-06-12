# Research: sources/rust/src/librustdoc/doctest/rust.rs

## Purpose
This file collects doctests from Rust source HIR. It walks crate items, trait/impl/foreign items, variants, and fields; extracts doc strings; honors configuration attributes; tracks logical item paths and spans; and emits `ScrapedDocTest` records.

## Important APIs/data structures
- `RustCollector` stores source map, collected tests, current logical path, current doc span, and inherited global crate attrs.
- `RustCollector` implements `DocTestVisitor` to turn Markdown code blocks into `ScrapedDocTest`s with file/line/span information.
- `HirCollector<'tcx>` owns `ErrorCodes`, `TyCtxt`, and the collector.
- `HirCollector::collect_crate` is the public collection entry point.
- `visit_testable` is the central helper for cfg filtering, doc-test attr extraction, doc string parsing, path stack management, and nested HIR walking.

## Control flow
Collection starts at the crate root, visits a testable node, filters it out if its extracted cfg evaluates false, captures `#[doc(test(attr(...)))]` tokens into `global_crate_attrs`, pushes the item name when present, merges doc attributes via `Attributes::from_hir`, calculates the correct doc span, and passes the doc text to `markdown::find_testable_code`. It then walks nested HIR and restores global attr/path state. Visitor methods adapt each HIR node kind into a name and nested walk closure.

## Dependencies
The file depends on rustc HIR visitor APIs, source maps/spans, cfg evaluation, proc-macro token parsing for doc-test attrs, rustdoc clean attribute helpers, markdown doctest parsing, and `ScrapedDocTest`/`DocTestVisitor`.

## Integration points
`doctest::run` constructs `HirCollector` after parsing a crate and uses its output to either extract doctest JSON or build runnable doctests. The collector passes `ExtraInfo` to markdown parsing so code-block validation can use rustc context.

## Risks
Span handling differs before and after Rust 2024 to preserve filesystem path resolution behavior. Token parsing for `doc(test(attr(...)))` is noted as a temporary workaround and may mis-handle future attribute API changes. Cfg filtering must match rustc behavior or rustdoc could test hidden/unconfigured examples. Path stack restoration is essential for correct test names.

## Test/build signals
Coverage comes from rustdoc doctest UI tests around item paths, cfg-gated docs, doc-test attributes, editions, included docs, and source spans. Compiler API changes to HIR visitors, attributes, or source map APIs will surface at build time.
