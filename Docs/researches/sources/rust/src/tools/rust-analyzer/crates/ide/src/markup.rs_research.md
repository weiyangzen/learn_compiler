# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/markup.rs

## Purpose

`markup.rs` defines rust-analyzer's lightweight wrapper for markdown-formatted UI text. The file centralizes the `Markup` type used when IDE features need to return rich text that LSP clients can display as markdown.

## Important APIs/data structures

- `Markup { text: String }` is a cloneable, hashable, equality-comparable wrapper around markdown text.
- `From<Markup> for String` consumes the wrapper.
- `From<String> for Markup` creates a wrapper without validation.
- `fmt::Display for Markup` delegates directly to the inner string.
- `Markup::as_str()` returns a borrowed view of the inner markdown.
- `Markup::fenced_block(contents)` creates a Rust fenced code block.
- `Markup::fenced_block_text(contents)` creates a text fenced code block.
- `impl_empty_upmap_from_ra_fixture!(Markup)` makes test fixture upmapping a no-op for this value type.

## Control flow

The module has no complex control flow. Constructors format fenced markdown strings with `format!`, conversions move strings in and out, and display writes the inner text unchanged.

## Dependencies

- `std::fmt` supports formatting and display.
- `ide_db::impl_empty_upmap_from_ra_fixture` integrates the type with fixture-based test infrastructure.

## Integration points

`Markup` is a boundary type for IDE responses that contain markdown. Other IDE modules can return `Markup` instead of raw `String` to signal markdown semantics. The fenced-block constructors standardize markdown code block generation for Rust snippets and text snippets.

## Risks

- The type does not validate or escape markdown; callers must ensure content is safe and well-formed.
- `fenced_block` and `fenced_block_text` interpolate contents directly, so contents containing triple backticks can break the intended fence.
- The file documents that markdown is used partly because LSP expects it, so client rendering differences remain an integration risk.

## Test/build signals

There are no in-file tests. Build coverage comes from type-checking downstream IDE features that construct or consume `Markup`, plus fixture upmapping tests that require the generated trait implementation to compile.
