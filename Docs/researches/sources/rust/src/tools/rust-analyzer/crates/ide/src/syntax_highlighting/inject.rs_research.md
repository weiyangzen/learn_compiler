# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/inject.rs

## Purpose

This file performs recursive highlighting injection for Rust code embedded in raw rust-analyzer fixtures and documentation comments. It also highlights intra-doc links.

## Important APIs/data structures

- `ra_fixture` highlights source embedded in raw fixture strings and maps temporary-file ranges back into the original string literal.
- `doc_comment` highlights intra-doc links and Rust doctest code blocks inside documentation comments.
- `module_def_to_hl_tag` maps resolved documentation definitions to highlight tags.
- `RangeMapper` is used to build temporary source text and map highlighted ranges back to doc-comment ranges.

## Control flow

`ra_fixture` asks `Analysis::from_ra_fixture_with_on_cursor` to parse the literal as fixture text. It marks fixture cursor/range syntax as injected keywords, highlights each temporary file with the normal highlighter, maps ranges up to the original literal, marks them `Injected`, and preserves open/close quote highlighting.

`doc_comment` first obtains doc attributes and the owning definition. It extracts intra-doc links, maps link ranges to AST ranges, resolves each link against the documented definition, and emits documentation/injected/intra-doc-link highlights. It then scans doc lines for Rust fences, builds a synthetic `fn doctest() { ... }` file while skipping hidden leading `#` markers, runs highlighting on that temporary file, and maps resulting ranges back into the documentation source.

## Dependencies

The file depends on HIR semantics/file ids, documentation extraction, doc-link resolution, rustdoc fence detection, `Analysis::from_single_file`, fixture parsing, `RangeMapper`, syntax string/doc APIs, and shared highlight config/range/tag types.

## Integration points

The parent traversal calls `doc_comment` when leaving syntax nodes so injected documentation ranges can override broader comment highlights. `string_injections` calls `ra_fixture` for raw strings recognized as rust-analyzer fixtures. Both paths recursively call the main `highlight` pipeline.

## Risks

Recursive highlighting can be expensive for large docs or fixtures. Mapping correctness is critical; bad `RangeMapper` inputs would panic or misplace ranges when inserted into `Highlights`. Rustdoc fence detection and hidden-line handling must track Rustdoc behavior. The fallback proc-macro cwd uses `/` when no crate is known, which is pragmatic but environment-dependent.

## Test/build signals

There are no in-file tests. The parent syntax-highlighting tests exercise fixture and doctest injection paths, while compile-time coverage tracks changes in doc-link, documentation, and fixture APIs.
