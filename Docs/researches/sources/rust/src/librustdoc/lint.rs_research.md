# Research: sources/rust/src/librustdoc/lint.rs

## Purpose

This file declares rustdoc-specific lints and provides helper setup for lint levels. It registers the `rustdoc::` lint namespace, default lint levels, renamed lints, and the `rustdoc::all` group.

## Important APIs and Data Structures

- `init_lints` takes allowed lint names, explicit lint options, and a filter callback, then returns adjusted lint options and lint caps.
- `declare_rustdoc_lint!` wraps `declare_tool_lint!` for rustdoc lints.
- Declared lints include `BROKEN_INTRA_DOC_LINKS`, `PRIVATE_INTRA_DOC_LINKS`, `INVALID_CODEBLOCK_ATTRIBUTES`, `MISSING_CRATE_LEVEL_DOCS`, `MISSING_DOC_CODE_EXAMPLES`, `PRIVATE_DOC_TESTS`, `INVALID_HTML_TAGS`, `BARE_URLS`, `INVALID_RUST_CODEBLOCKS`, `UNESCAPED_BACKTICKS`, and `REDUNDANT_EXPLICIT_LINKS`.
- `RUSTDOC_LINTS` is a lazy vector of rustdoc lint definitions.
- `register_lints` registers lint definitions, the stable group, renamed aliases, and removed lints.

## Control Flow

`init_lints` starts by allowing `warnings` and user-specified lints, iterates hardwired and soft lints, applies the callback to lints that should not be globally allowed, then caps most other lints at `Allow`. `register_lints` registers all rustdoc lints with the compiler lint store, creates the lint group excluding feature-gated lints, and installs historical rename mappings.

## Dependencies

The file depends on `rustc_lint`, `rustc_lint_defs`, `rustc_session::lint`, `Session`, `LintStore`, `LintId`, and `rustc_data_structures::fx::FxHashMap`.

## Integration Points

- `config` and `lib.rs` use lint registration/setup when building compiler configuration.
- Passes such as `collect_intra_doc_links`, `check_doc_test_visibility`, and `passes/lint.rs` emit these lints.
- Users address these lints through `rustdoc::lint_name` attributes or command-line lint flags.

## Risks

Default levels and feature gates define public behavior. `init_lints` deliberately prevents `warnings` from enabling every rustdoc-disabled compiler lint, so changes can affect warning volume dramatically. Rename mappings preserve backward compatibility and should not be removed casually.

## Test and Build Signals

Rustdoc UI lint tests validate default levels, groups, renames, and diagnostics. Compiler build errors catch declaration API changes. Feature-gated lint tests are needed for `MISSING_DOC_CODE_EXAMPLES`.
