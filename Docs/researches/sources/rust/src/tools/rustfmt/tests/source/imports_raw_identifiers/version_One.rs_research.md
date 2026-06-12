# Research: sources/rust/src/tools/rustfmt/tests/source/imports_raw_identifiers/version_One.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `version: One`. Fixture metrics: 5 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `websocket::client::ClientBuilder`, `websocket::r#async::futures::Stream`, `websocket::result::WebSocketError`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports_raw_identifiers/version_One.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `version: One`.
