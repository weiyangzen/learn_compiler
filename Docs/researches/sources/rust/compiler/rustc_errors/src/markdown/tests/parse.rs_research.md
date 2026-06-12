# Research: sources/rust/compiler/rustc_errors/src/markdown/tests/parse.rs

## Purpose
This file tests the private markdown parser and normalization behavior. Because it is included from `parse.rs`, it can exercise private helper functions as well as the public parser entry point.

## Important APIs and data structures
The tests use `MdTree`, `MdStream` via `Vec<MdTree>::into`, parser helpers such as `parse_simple_pat`, `parse_heading`, `parse_codeinline`, `parse_codeblock`, `parse_any_link`, `get_indented_section`, `parse_unordered_li`, `parse_ordered_li`, and `entrypoint`. `ParseOpt` is aliased as `PO`.

## Control flow
Individual tests construct markdown snippets, parse them, and compare exact AST tokens plus remaining byte slices for lower-level parsers. Higher-level tests call `entrypoint` to verify normalization: paragraph break insertion/removal, reference link resolution, comment/link-def removal, list handling, text replacement, and whitespace trimming.

## Dependencies
The file depends on private items from `markdown/parse.rs` through `use super::*` and uses the public AST from `markdown/mod.rs`. It uses only standard assertions and UTF-8 conversion.

## Integration points
These tests protect `MdStream::parse_str` indirectly and ensure `term.rs` receives normalized AST shapes it expects. They also act as executable documentation for the supported markdown subset.

## Risks
Expected ASTs are highly specific to parser heuristics rather than a formal markdown specification. If parser behavior changes intentionally, many snapshots need updates. Tests cover many common cases but do not exhaust malformed UTF-8, all escaping combinations, or deeply nested structures.

## Test/build signals
Named tests cover simple delimiter parsing, comments, headings, inline code, code blocks, links, indented sections, heading/newline breaks, wrapped emphasis, missing text around formatting, mixed lists and reference links, dense block separation, line-start code, code in parentheses, space-prefixed lists, snake_case, codeblock trailing whitespace, and list-item leading whitespace.
