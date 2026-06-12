# Research: sources/rust/src/librustdoc/passes/lint/check_code_block_syntax.rs

## Purpose
This lint validates Rust syntax inside rustdoc Rust code blocks. It reports parse failures and empty fenced Rust blocks, while suggesting `text` fences for non-Rust snippets.

## Important APIs/Data Structures
`visit_item` finds Rust code blocks with `markdown::rust_code_blocks`. `check_rust_syntax` maps rustdoc lines through `markdown::map_line(...).for_code()`, parses them through `rustc_parse::source_str_to_stream`, and captures diagnostics in a custom `BufferEmitter`. `CodeblockError` implements `Diagnostic` to turn buffered parse messages into a lint.

## Control Flow
For local items, `visit_item` builds `ExtraInfo` from the item def id and attribute span, then checks every Rust code block. The checker constructs an isolated `ParseSess`, source map, and expansion span using the code block edition or the session edition. It catches fatal parser errors, records whether the token stream is empty, maps the markdown code range back to a source span, and emits `INVALID_CODEBLOCK_ATTRIBUTES` when parse diagnostics or empty-code conditions require it.

## Dependencies
The file depends on rustc parser/session/span internals, `rustc_driver::catch_fatal_errors`, rustdoc markdown code-block extraction, and `source_span_for_markdown_range`.

## Integration Points
It runs inside rustdoc linting and feeds diagnostics through rustc's lint infrastructure. Suggestions target the opening fence when precise spans are available.

## Risks
Parser setup must mirror enough compiler context to respect editions. Suggestions for `ignore` blocks are intentionally conservative because attribute order may vary. Fatal parser handling and diagnostic buffering are fragile integration points.

## Test/Build Signals
No unit tests live here. Build signal is rustdoc compilation; behavior should be covered by rustdoc UI tests for invalid or empty code block attributes.
