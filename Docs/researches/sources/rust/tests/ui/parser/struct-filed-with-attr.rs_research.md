# Research: sources/rust/tests/ui/parser/struct-filed-with-attr.rs

## Purpose
This UI test checks parser recovery and rustfix diagnostics when a struct field is missing a comma before the next field's attribute. It is tied to issue 100461 and aims to keep the diagnostic helpful when `#` follows an unterminated field.

## Important APIs/Data Structures
The file defines struct `Feelings` with fields `owo` and `uwu`, plus an `impl Feelings` method `hmm`. The important syntax is `owo: bool` without a trailing comma followed by `#[allow(unused)] uwu: bool`.

## Control Flow
The parser reads the struct field list, reaches the attribute token after `owo: bool`, and reports `expected ',', or '}', found '#'`. It then recovers enough to parse the attributed `uwu` field and the later impl method.

## Dependencies
There are no external dependencies. The test depends on struct field parsing, attribute parsing on fields, and rustfix-capable suggestion infrastructure.

## Integration Points
The `//@ run-rustfix` directive makes this an integration test for machine-applicable recovery suggestions. The later `impl` verifies parsing continues past the malformed struct declaration.

## Risks
Parser recovery around attributes may either misinterpret the attribute as belonging to the previous field or fail to recover the next field. Suggestion span changes can break rustfix expectations.

## Test/Build Signals
The expected signal is a compile error at the attribute token and a rustfix run that can apply the missing separator fix. Successful recovery should leave `impl Feelings` parseable.
