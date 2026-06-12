# Research: sources/rustfmt/tests/source/where-clause-rfc.rs

## Purpose

This fixture exercises modern where-clause placement rules across functions, trait methods, tuple structs, braced structs, traits, impl methods, and a very long real-world generic function.

## Important APIs and Data Structures

Important constructs include generic functions with and without return types, trait method declarations, tuple structs, braced structs, `where F: FnMut(...)`, higher-ranked `for<'b>` bounds, associated type projections, and long Diesel-style bounds.

## Control Flow

Rustfmt decides whether a `where` clause remains on the signature line or moves to its own block, then formats predicates, commas, braces, and semicolons according to width and RFC-style layout rules.

## Dependencies

It depends on signature formatting, generic parameter handling, where-clause rewriting, width heuristics, and associated type bound formatting.

## Integration Points

The fixture integrates with rustfmt's where-clause regression suite and references issues such as higher-ranked closure bounds and long Diesel update bounds.

## Risks

Risks include unstable line-breaking near the width boundary, dropped trailing commas in complex clauses, bad indentation for higher-ranked bounds, and unreadable long associated-type projections.

## Test and Build Signals

Signals are rustfmt fixture diffs, particularly for exactly-at-width signatures and multi-predicate where clauses.
