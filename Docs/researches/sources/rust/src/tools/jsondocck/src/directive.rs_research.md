# Research: sources/rust/src/tools/jsondocck/src/directive.rs

## Purpose

Defines `jsondocck` directive syntax and executes checks against cached rustdoc JSON values.

## Important APIs/Data Structures

`Directive` stores kind, JSONPath, and source line. `DirectiveKind` covers `has`, `!has`, `is`, `!is`, `ismany`, `count`, and `set`. Helpers `get_one` and `string_to_value` compare literal JSON values or variables.

## Control Flow

`DirectiveKind::parse` maps parsed directive names and arguments to a kind and path. `Directive::check` evaluates the path, then verifies existence, absence, exact value, set equality, count, or captures a variable.

## Dependencies

Depends on `serde_json::Value`, `Cow`, and `Cache` for JSONPath selection and variables.

## Integration Points

Used by `main.rs` after extracting `//@` directives from templates. This file implements the actual assertion semantics for rustdoc JSON tests.

## Risks

Argument validation often uses `assert` or `panic`, so malformed directives can abort. `ismany` set comparison is O(n squared) but intended for tiny matches. Variable lookup panics if missing.

## Test/Build Signals

Signals are directive failure messages with source line printed by `main.rs`; tests should cover each directive kind, variables, multi-match behavior, and invalid directive syntax.
