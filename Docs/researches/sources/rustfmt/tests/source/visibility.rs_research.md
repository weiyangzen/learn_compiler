# Research: sources/rustfmt/tests/source/visibility.rs

## Purpose

This fixture checks formatting of restricted visibility syntax inside nested modules.

## Important APIs and Data Structures

Important syntax includes `pub mod`, nested modules, and `pub(in outer_mod)`, `pub(super)`, and `pub(self)` function visibility qualifiers with deliberately inconsistent spacing.

## Control Flow

Rustfmt descends through the module tree, normalizes visibility qualifier spacing, and formats the function items while preserving the intended module-relative paths.

## Dependencies

It depends on rustfmt item formatting, visibility AST handling, and module indentation.

## Integration Points

The file integrates with regression coverage for Rust visibility modifiers, especially issue-tagged formatting of `pub(...)` forms.

## Risks

Risks include inserting or removing spaces inside `pub(...)`, misformatting paths such as `in outer_mod`, or over-indenting nested modules.

## Test and Build Signals

Signals are rustfmt fixture comparisons for the visibility source file.
