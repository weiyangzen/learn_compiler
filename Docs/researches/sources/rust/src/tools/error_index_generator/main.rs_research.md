# Research: sources/rust/src/tools/error_index_generator/main.rs

## Purpose

Generates the Rust compiler error code index as either markdown or mdBook HTML from the canonical `rustc_error_codes` list and included per-error markdown files.

## Important APIs/Data Structures

`DIAGNOSTICS` is generated through `rustc_error_codes::error_codes!`. `OutputFormat` parses CLI format. `render_markdown`, `add_rust_attribute_on_codeblock`, `render_html`, `main_with_result`, and `parse_args` implement generation modes.

## Control Flow

Startup initializes rustc logging, parses optional format and destination, then renders markdown or HTML. HTML mode builds an introduction, chapter per error, loads mdBook config, builds into `error_codes`, and writes a top-level redirect page.

## Dependencies

Depends on rustc private crates, `mdbook-driver`, `mdbook-summary`, filesystem APIs, and error-code markdown files under `compiler/rustc_error_codes`.

## Integration Points

Integrated into Rust documentation generation. Generated HTML includes `book_config.toml`, `error-index.js`, and redirect behavior for historical top-level links.

## Risks

The code uses string manipulation to add `rust` to code fences, which can mis-handle unusual markdown fences. Unknown output formats panic. It depends on exact source tree layout for `include_str!` paths.

## Test/Build Signals

Build signals include rustc_private availability and mdBook build success. Output validation should check markdown mode, HTML chapter generation, search assets, and redirect page placement.
