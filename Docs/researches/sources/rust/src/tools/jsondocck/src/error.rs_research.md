# Research: sources/rust/src/tools/jsondocck/src/error.rs

## Purpose

Defines the lightweight error record used to report failed `jsondocck` directives.

## Important APIs/Data Structures

`CkError` stores a failure `message` and the originating `Directive`.

## Control Flow

Main code constructs this struct when `Directive::check` returns `Err`, then later prints template path, directive line, and message.

## Dependencies

Depends on the local `Directive` type.

## Integration Points

Connects directive checking with CLI error reporting without embedding printing logic in the directive module.

## Risks

The type has no additional context beyond the directive and message, so parse errors and JSONPath syntax errors are handled elsewhere or can panic.

## Test/Build Signals

Signals are visible only through `jsondocck` failure output in `main.rs`.
