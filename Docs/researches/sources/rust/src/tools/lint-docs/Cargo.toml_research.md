# Research: sources/rust/src/tools/lint-docs/Cargo.toml

## Purpose

Declares the `lint-docs` tool that extracts lint documentation from rustc source into rustc book markdown.

## Important APIs/Data Structures

The manifest sets edition 2021 and depends on `rustc-literal-escaper`, `serde_json`, `tempfile`, and `walkdir`.

## Control Flow

Cargo builds a library with extraction logic and a binary CLI in `src/main.rs`.

## Dependencies

Depends on rustc source formatting conventions and a supplied rustc executable at runtime.

## Integration Points

Used by bootstrap/tests to keep compiler lint docs synchronized with `declare_lint!` doc comments.

## Risks

The manifest cannot encode runtime rustc/source requirements. Dependency changes can affect doc string unescaping or temp file handling.

## Test/Build Signals

Build signals include successful library/binary compilation; runtime signals come from `./x.py test --keep-stage=0 src/tools/lint-docs`.
