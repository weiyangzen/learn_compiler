# Research: sources/rust-clippy/clippy_lints/src/unsafe_removed_from_name.rs

## Purpose
Defines `UNSAFE_REMOVED_FROM_NAME`, warning when an import alias drops `unsafe` from the imported item name.

## Important APIs/Data Structures
`UnsafeNameRemoval` is an early pass; helpers `check_use_tree`, `unsafe_to_safe_check`, and `contains_unsafe` perform recursive analysis.

## Control Flow
For each use item, the pass recursively walks nested use trees. Simple aliases other than `_` compare the final original segment name with the alias and lint if the original contains `Unsafe` or `unsafe` but the alias does not.

## Dependencies
Uses rustc AST use-tree structures, early lint context, spans, identifiers, and `span_lint`.

## Integration Points
Runs as an early syntactic lint independent of name resolution.

## Risks
The string heuristic can flag names containing `unsafe` for reasons unrelated to safety and misses aliases that retain the substring but still obscure meaning.

## Test/Build Signals
Test nested imports, `UnsafeCell as Cell`, snake-case unsafe names, aliases to `_`, aliases retaining `unsafe`, globs, and imports without aliases.
