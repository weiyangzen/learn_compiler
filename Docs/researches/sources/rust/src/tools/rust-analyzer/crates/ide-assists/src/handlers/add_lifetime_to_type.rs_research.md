# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_lifetime_to_type.rs

## Purpose
This handler adds a new lifetime parameter to a struct, enum, or union and applies that lifetime to borrowed field types that are missing a lifetime or use `'_`.

## Important APIs/Data Structures
`add_lifetime_to_type` is the handler. `fetch_borrowed_types`, `find_ref_types_from_field_list`, and `infer_lifetimes` collect edit operations. `Change` records either `Replace(SyntaxToken)` for `'_` or `Insert(SyntaxToken)` after an `&`.

## Control Flow
The handler starts from a focused `ast::RefType` and rejects references that already have a named lifetime. It then finds the containing ADT and rejects ADTs that already have any lifetime parameter. It collects all field-reference lifetime changes, inserts `<'a>` after the ADT name or `'a, ` after an existing generic `<`, then applies every collected replace/insert.

## Dependencies
It depends on syntax AST traits for ADTs, generic params, names, fields, tokens, and node traversal, plus local assist APIs.

## Integration Points
The assist registers `AssistId::quick_fix("add_lifetime_to_type")`. It is purely syntactic and does not use HIR; it integrates with syntax trees and source-change insert/replace edits.

## Risks
The handler refuses ADTs with existing lifetime parameters rather than selecting or adding another lifetime. `infer_lifetimes` skips function pointer types and type-bound lists, which avoids some false edits but may miss desired nested references. The lifetime name is fixed as `'a`.

## Test/Build Signals
Local tests cover structs, enums, unions, tuple and record fields, multiple references, placeholder lifetime replacement, generic parameter insertion, and non-applicability when a named lifetime already exists or no field references are present.
