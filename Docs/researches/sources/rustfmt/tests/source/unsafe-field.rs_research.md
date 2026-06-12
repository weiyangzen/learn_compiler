# Research: sources/rustfmt/tests/source/unsafe-field.rs

## Purpose

This fixture checks rustfmt handling for the unstable `unsafe_fields` feature on struct, enum variant, and union fields.

## Important APIs and Data Structures

Important syntax includes `#![feature(unsafe_fields)]`, `unsafe field: ()` in a struct, an enum struct variant, and a union.

## Control Flow

Rustfmt parses each container, associates the `unsafe` field qualifier with the following field name, and rewrites indentation from a deliberately split two-line form.

## Dependencies

It depends on rustfmt parser support for unsafe field grammar and the field-formatting machinery shared by structs, enum variants, and unions.

## Integration Points

The file integrates with rustfmt syntax coverage for unstable field modifiers and with union field formatting covered by nearby fixtures.

## Risks

Risks include losing the `unsafe` qualifier, placing it as a standalone item, or supporting it in structs but not enum variants/unions.

## Test and Build Signals

Signals are fixture output diffs and parser errors when rustfmt's syntax support falls behind rustc's feature-gated grammar.
