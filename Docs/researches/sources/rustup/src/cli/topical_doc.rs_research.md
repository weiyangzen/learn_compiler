# Research: sources/rustup/src/cli/topical_doc.rs

## Purpose

This module resolves a Rust documentation topic string to a local HTML path inside an installed documentation root. It supports top-level crates, keywords, primitives, macros, module indexes, and item pages under modules.

## Important APIs and Data Structures

`DocData` carries the original topic, final subtopic, and documentation root. `local_path(root, topic)` is the primary API and returns a relative `PathBuf` for the matching HTML file. Helpers include `index_html`, `dir_into_vec`, and `search_path`.

## Control Flow

`local_path` splits the topic on `::`, builds a candidate work path, and recognizes single-segment forced prefixes such as `keyword:fn`, `primitive:usize`, or `macro:file`. For `std`, `core`, and `alloc` it returns `index.html` if present. Single unqualified names search `std` for `keyword`, `primitive`, then `macro` files. Two-segment paths first try module `index.html`; if absent they search the parent for top-level keyword/primitive/macro pages. Longer paths first try an index at the full path, then search the parent directory for item kinds such as `fn`, `struct`, `trait`, `enum`, `type`, `constant`, and `union`.

## Dependencies

It uses `std::fs::read_dir`, `OsString` comparisons, `anyhow` context, and filesystem presence checks. Test data referenced in comments lives under `crate::test::topical_doc_data`.

## Integration Points

The CLI documentation command can use this resolver to convert user topics into paths under `share/doc/rust/html`. The test support module mirrors expected path cases and should be kept in sync with this resolver.

## Risks

The lookup depends on rustdoc filename conventions and ordered keyword preference. The single-segment forced-prefix syntax only works when the topic does not contain `::`. Directory entry comparison is exact and filesystem-sensitive. Missing files produce a generic "No document" error.

## Test/Build Signals

The file has no local tests, but the large inline table explicitly points maintainers to `tests/mock/topical_doc_data.rs`/test support data. Any behavior change should update those fixtures.
