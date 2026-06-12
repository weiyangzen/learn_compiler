# Research: sources/rust/compiler/rustc_lint/src/nonstandard_style.rs

## Purpose

This file implements Rust naming-style lints: `non_camel_case_types`, `non_snake_case`, and `non_upper_case_globals`. It checks type-like names early and value/module/global names late, producing suggestions that handle Unicode and reserved identifiers.

## Important APIs and Data Structures

Passes are `NonCamelCaseTypes`, `NonSnakeCase`, and `NonUpperCaseGlobals`. Important helpers include `char_has_case`, `changes_when_titlecased`, `not_camel_case`, `is_upper_camel_case`, `to_upper_camel_case`, `NonSnakeCase::to_snake_case`, and `check_upper_case`. `NonUpperCaseGlobalGenerator` lazily computes diagnostics. The file defines an inner `UsageCollector` visitor to update local usages for non-exported globals.

## Control Flow

The camel-case early pass checks AST items, trait items, enum variants, generic type params, and inherent associated types, skipping `repr(C)` items. The snake-case late pass checks crate names, lifetimes, functions, methods, modules, fn pointer parameter names, trait method parameters, bindings, and struct fields. The upper-case late pass checks statics, consts, associated constants, constants used in patterns, and const generic params; for non-exported items it can collect and suggest usage updates.

## Dependencies

Dependencies include AST and HIR, attribute parsing, crate type configuration, ABI information, visibility queries, HIR visitors, spans/snippets, and diagnostics from `lints.rs`.

## Integration Points

It splits work between early and late linting to match available information: syntax-level type names early, type/visibility/context-sensitive checks late. `#[cfg(test)]` pulls in the listed unit tests.

## Risks

Unicode case conversion is hard, especially titlecase and final sigma handling. Suggesting reserved identifiers or renaming exported globals can be wrong. Some associated-type checks in impls do not respect item-level `#[allow]`, as noted in the source.

## Test/Build Signals

Build checks AST/HIR API use. Unit tests cover camel-case conversion. UI tests should cover crate types, `no_mangle` ABI exceptions, reserved identifiers, exported versus local globals, pattern constants, and Unicode edge cases.
