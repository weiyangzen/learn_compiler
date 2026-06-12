# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_derive.rs

## Purpose

This handler implements the `generate_derive` assist. It adds a `#[derive()]` attribute to a struct, enum, or union-like ADT, or moves the cursor into an existing derive attribute so the user can add another derived trait.

## Important APIs and Data Structures

- `generate_derive` is the only assist entry point in this file.
- `ast::Adt` identifies the nominal item under the cursor.
- `HasAttrs::attrs` and `as_simple_call` are used to find an existing `derive` attribute.
- `IndentLevel` and `syntax_editor::Position` preserve formatting when inserting a new attribute.
- Snippet support is required through `ctx.config.snippet_cap`; without it the assist does not run.

## Control Flow

The handler finds the ADT under the cursor and scans its attributes for a simple `derive` call. If one exists and has a right delimiter, it registers an assist that adds a tabstop before that delimiter. If no usable derive attribute exists, it builds a new outer `#[derive()]` attribute, inserts it after leading attrs/comments/whitespace but before the item body, and places a snippet tabstop before the closing delimiter.

## Dependencies

The handler uses the syntax crate for AST nodes, tokens, trivia kinds, and syntax editing. It uses `AssistContext`, `AssistId`, and `Assists` from the assist crate. There are no HIR dependencies in this file; behavior is purely syntax driven.

## Integration Points

The assist is registered as `generate_derive` and targets the whole ADT syntax range. It integrates with the snippet system by calling `edit.make_tabstop_before` or `edit.add_tabstop_before_token`, so editor clients can position the cursor inside the derive list.

## Risks

The assist intentionally treats malformed or non-call `#[derive]` attributes as absent and inserts a new derive attribute. This is predictable but can create multiple derive-like attributes in recovery cases. Because snippet support is mandatory, clients without snippet capability will not see the assist. Insertion logic must preserve doc comments and existing attributes; regressions here would produce misplaced derives.

## Test and Build Signals

Tests cover adding a new derive, using an existing derive with parentheses or brackets, handling malformed `#[derive]`, insertion after doc comments, nested module indentation, and target range selection.
