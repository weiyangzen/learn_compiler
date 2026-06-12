# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/reorder_fields.rs

## Purpose
Implements `reorder_fields`, which reorders fields in record literals and record patterns to match the declaration order of the referenced struct.

## Important APIs/data structures
- `reorder_fields(acc, ctx)` is the assist entry point.
- `compute_fields_ranks(path, ctx)` resolves the path to a struct and maps field names to declaration indexes.
- `replace(editor, fields, sorted_fields)` swaps each field syntax node with its sorted counterpart.
- `Either<ast::RecordExpr, ast::RecordPat>` and `Either` for field lists support expressions and patterns in one code path.
- `FxHashMap<String, usize>` stores field rank lookup.
- `itertools::Itertools::sorted_unstable_by_key` orders fields.

## Control flow
1. Finds a path at the cursor and casts its parent to either a record expression or record pattern.
2. Chooses an edit root from the covering element's node or token parent.
3. Resolves the path to a struct and computes declaration-order ranks.
4. Extracts the record field list and sorts fields by rank, using `usize::MAX` for unknown fields.
5. Compares current field order with sorted order; if already sorted, rejects.
6. Registers a rewrite assist and replaces each existing field node with the corresponding sorted field node.

## Dependencies
- Depends on HIR path resolution to identify struct definitions and fields.
- Depends on syntax-level replacement for record expr and record pat fields.
- Uses `SmolStr` and raw identifier trimming for field-name matching.

## Integration points
- Registered as `AssistId::refactor_rewrite("reorder_fields")`.
- Supports both construction and pattern matching sites through shared logic.
- Works locally in the current file; no cross-file edits are needed.

## Risks
- Unknown fields sort to the end; malformed or macro-expanded syntax may produce less predictable ordering.
- Replacing field nodes pairwise assumes original trivia attached to fields remains acceptable after swapping.
- Field ranks are based on resolved struct fields, so union/enum variants or unresolved paths are unsupported.
- Raw identifiers are normalized by trimming `r#`, matching HIR field names.

## Test/build signals
- Tests cover sorted-field rejection, empty fields, struct literal reordering, record pattern reordering, raw identifiers, shorthand or ref/mut patterns, and partial field lists.
- Coverage marker `reorder_sorted_fields` confirms the no-op path.
