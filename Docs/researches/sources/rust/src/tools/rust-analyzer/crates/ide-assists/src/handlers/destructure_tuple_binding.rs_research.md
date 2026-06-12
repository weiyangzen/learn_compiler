# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/destructure_tuple_binding.rs

## Purpose
Implements `destructure_tuple_binding`, replacing a tuple-typed local binding with a tuple pattern and updating tuple index field accesses in the current file.

## Important APIs/Data Structures
The public entry point calls `destructure_tuple_binding_impl` with sub-pattern mode disabled. `TupleData` stores the original `IdentPat`, optional reference kind, generated field names, and same-file usages. `AssignmentEdit` represents the binding-pattern change. `EditTupleUsage` represents either a field-access replacement or a comment-wrapped unsupported usage.

## Control Flow
The assist rejects ident patterns that already use `@` subpatterns, infers the binding type, strips references, and requires non-empty tuple fields. It generates names from field types via `suggest_name::NameGenerator`, falling back to `_0`, `_1`, and so on. The assignment edit replaces the identifier with a tuple pattern, or handles shorthand record fields specially. Usage edits detect `.0`, `.1`, etc. through path and field-expression ancestry and replace them with generated names. Unsupported whole-variable usages are wrapped in block comments unless sub-pattern mode is enabled.

## Dependencies
The handler uses semantic type lookup and local definition usage search via `Definition::Local` and `SearchScope::single_file`. It depends on `suggest_name`, `TextRange`, `itertools::Itertools`, `determine_ref_and_parens`, `cover_edit_range`, and syntax factory/editor APIs.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("destructure_tuple_binding")`. There is also infrastructure for `destructure_tuple_binding_in_sub_pattern`, but the public wrapper currently passes `false`, so the normal exposed assist destructures in place. Snippet support adds a tabstop annotation on the first generated tuple field when available.

## Risks
Unsupported usages are not semantically rewritten and are instead commented out, requiring manual repair. Tuple index detection depends on a specific AST ancestry and skips parenthesized path expressions, so unusual macro or syntax shapes may be missed. Reference tuple bindings need `determine_ref_and_parens` to preserve borrowing behavior.

## Test/Build Signals
Tests cover rejection for unit and non-tuple bindings, two- and three-tuples, direct index replacement, parenthesized tuple variables, function calls and invalid indices being commented, shadowed variables, method calls on tuple items, shorthand record fields, references, mutable references, and sub-pattern-specific behavior behind the helper mode.
