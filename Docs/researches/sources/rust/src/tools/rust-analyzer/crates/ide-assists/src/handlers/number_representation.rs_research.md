# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/number_representation.rs

## Purpose
Implements `reformat_number_literal`, an assist that adds digit separators to long integer literals or removes existing separators.

## Important APIs/data structures
- `reformat_number_literal(acc, ctx)` is the assist entry point.
- `remove_separators(acc, literal)` handles literals already containing underscores.
- `group_size(radix)` maps binary/hex to groups of 4 and octal/decimal to groups of 3.
- `MIN_NUMBER_OF_DIGITS_TO_FORMAT` is 5, preventing noisy assists for short literals.
- `ast::LiteralKind::IntNumber`, `split_into_parts`, and `radix` provide parsed literal structure.
- `utils::add_group_separators` performs separator insertion.

## Control flow
1. Finds a literal at the cursor and requires it to be an integer literal.
2. If the literal already contains `_`, registers a grouped assist to remove all separators.
3. Otherwise splits the literal into prefix, digit value, and suffix.
4. Rejects digit values shorter than 5 characters.
5. Computes a radix-specific group size, inserts separators into the value, then preserves prefix and suffix.
6. Registers the replacement under the "Reformat number literal" assist group.

## Dependencies
- Uses syntax token parsing for Rust integer literal components.
- Uses a shared utility for grouping separator insertion.
- Depends on assist grouping via `GroupLabel` so add/remove variants are presented consistently.

## Integration points
- Registered as `AssistId::refactor_inline("reformat_number_literal")`.
- Emits direct range replacement on the integer token.
- Integrates with tests that select assist by label and verify targets.

## Risks
- Threshold and group sizes are policy choices; changing them affects assist availability.
- Separator removal is unconditional for any `_` in the literal text.
- The handler only supports integer literals, not floats or other numeric syntax.

## Test/build signals
- Tests validate grouping utility behavior, targets for binary/octal/decimal/hex/suffixed literals, short-literal rejection, and label-specific application.
- Build signal is ordinary ide-assists crate tests.
