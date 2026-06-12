# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/duplicate_underscore_argument.rs

## Purpose
Provides the helper for the functions lint `DUPLICATE_UNDERSCORE_ARGUMENT`, detecting arguments like `foo` and `_foo` in the same function signature.

## Important APIs/Data Structures
The file exposes `pub(super) fn check` for an early AST `FnKind`. It uses an `FxHashMap<String, Span>` to remember non-underscore argument names.

## Control Flow
The helper iterates function inputs. For simple identifier patterns, names without a leading underscore are registered. Names with a leading underscore are stripped and compared against registered non-underscore names. If a match exists, the lint is emitted at the original non-underscore argument span.

## Dependencies
Uses rustc AST pattern kinds, early lint context, `FxHashMap`, spans, and the parent module's lint declaration.

## Integration Points
Called from the surrounding `functions` lint module's early function checks.

## Risks
Only plain identifier patterns are considered. The lint reports the earlier argument span rather than the underscore argument span, which may affect diagnostic ergonomics.

## Test/Build Signals
Tests should include `foo, _foo`, ordering variants, multiple duplicates, patterns that are not identifiers, already-underscore-only names, and macro-generated function signatures.
