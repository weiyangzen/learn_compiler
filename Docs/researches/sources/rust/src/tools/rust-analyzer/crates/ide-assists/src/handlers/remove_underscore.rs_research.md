# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/remove_underscore.rs

## Purpose
Implements `remove_underscore_from_used_variables`, which renames a used local variable from `_name` to `name` and updates all references.

## Important APIs/data structures
- `remove_underscore(acc, ctx)` is the assist entry point.
- `NameClass::classify` handles definitions at `ast::Name`.
- `NameRefClass::classify` handles references at `ast::NameRef`.
- `Definition::Local` is the only accepted definition kind.
- `RenameDefinition::Yes` and `def.rename` produce the cross-reference source change.
- Field shorthand classifications map back to local definitions or refs.

## Control flow
1. Tries to find an `ast::Name` at the cursor; if present, requires text starting with `_` and classification as a local definition or local shorthand.
2. Otherwise tries `ast::NameRef`, requiring leading `_` and classification as a local reference or shorthand.
3. Rejects if the resolved local has no usages.
4. Computes the new name by trimming all leading underscores.
5. Registers a refactor targeting the original name range.
6. On edit, invokes the rename engine with the configured rename settings and stores the resulting source change.

## Dependencies
- Depends on ide-db name classification and rename infrastructure.
- Depends on HIR-backed usage search to ensure the variable is actually used.
- Uses syntax only to find the name token and range.

## Integration points
- Registered as `AssistId::refactor("remove_underscore_from_used_variables")`.
- Integrates with the same rename engine used by editor rename functionality, so multi-file/local shorthand updates are centralized.
- Respects `ctx.config.rename_config()`.

## Risks
- Trimming all leading underscores may turn `__x` into `x`.
- Rename can fail, but this handler currently unwraps the result after prior checks.
- Only local variables are supported; fields, items, and other definitions are rejected.
- The assist is gated on at least one usage, so intentionally unused underscore-prefixed locals are left alone.

## Test/build signals
- Tests cover definition and reference invocation, shorthand cases, unused rejection, no-underscore rejection, non-local rejection, and reference updates.
- Build signal is integration with rename source-change generation.
