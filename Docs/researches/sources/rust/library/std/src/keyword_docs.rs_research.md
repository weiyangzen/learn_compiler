# Research: sources/rust/library/std/src/keyword_docs.rs

## Purpose
This file provides rustdoc keyword documentation for Rust language keywords. It is included at the `std` crate root so rustdoc can render keyword pages from modules marked with `#[doc(keyword = "...")]`.

## Important APIs and Data Structures
- The file contains private empty modules such as `as_keyword`, `break_keyword`, `const_keyword`, `fn_keyword`, `trait_keyword`, `unsafe_keyword`, `async_keyword`, `await_keyword`, `dyn_keyword`, and `union_keyword`.
- Each module is preceded by keyword-specific doc comments and a `#[doc(keyword = "...")]` attribute.
- Some modules include aliases, such as the uppercase `Self` alias on the `SelfTy` documentation and `promise` for `async`.

## Control Flow
There is no runtime control flow. Rustdoc consumes the attributes and documentation blocks, while the empty modules serve as anchors for generated documentation pages. The file is pulled into `lib.rs` with `include!("keyword_docs.rs")`.

## Dependencies
The main dependency is rustdoc's handling of `#[doc(keyword = ...)]`, intra-doc links, and examples. The documentation links to standard library modules, primitive docs, the Rust Reference, and the Rust Book. It also relies on crate-root inclusion because rustdoc expects primitive and keyword documentation modules at that level.

## Integration Points
`std/src/lib.rs` includes this file after `primitive_docs.rs`, making keyword pages part of the standard library documentation. The content integrates with language docs rather than runtime library APIs, and it affects public docs, search results, aliases, and examples visible on doc.rust-lang.org.

## Risks
- Broken intra-doc links or outdated language explanations can create rustdoc failures or misleading public documentation.
- Keyword docs cover syntax that evolves with editions and unstable features; examples must remain accurate for current Rust semantics.
- Because modules are empty, accidental item additions would create unexpected crate-root documentation surface.
- The file is long and documentation-only, so regressions are more likely to be rustdoc/link/test failures than compiler runtime failures.

## Test/Build Signals
Signals come from rustdoc builds, documentation tests embedded in the comments, tidy checks, and link validation. Normal library compilation includes the empty modules through `lib.rs`, but the substantive validation is documentation generation and doctest behavior.
