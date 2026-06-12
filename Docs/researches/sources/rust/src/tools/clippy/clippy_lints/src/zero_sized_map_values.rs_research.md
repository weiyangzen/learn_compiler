# Research: sources/rust/src/tools/clippy/clippy_lints/src/zero_sized_map_values.rs

## Purpose
This file implements `ZERO_SIZED_MAP_VALUES`, a pedantic lint that suggests using a set instead of a `HashMap` or `BTreeMap` whose value type is zero-sized.

## Important APIs/Data Structures
- `ZeroSizedMapValues` is a late lint pass over HIR types.
- `in_trait_impl` skips types appearing in trait implementation signatures.

## Control Flow
`check_ty` ignores expanded spans and trait impl contexts, converts the HIR type to a rustc type, requires a `HashMap` or `BTreeMap` diagnostic name, extracts the second generic argument, rejects unresolved/non-region/escaping-bound cases, computes layout, and emits help if the value layout is zero-sized.

## Dependencies
It uses Clippy diagnostics and HIR type conversion, rustc layout computation, type visitation, HIR parent-item APIs, map diagnostic symbols, and HIR impl metadata.

## Integration Points
The lint integrates with type layout to determine zero-sizedness and with HIR parent traversal to avoid changing trait implementation contracts.

## Risks
The lint can flag public signatures by design, as documented. It avoids compiler delayed bugs by skipping incomplete or escaping type information before layout computation.

## Test/Build Signals
Tests should cover `HashMap<K, ()>`, `BTreeMap<K, Zst>`, non-ZST values, associated/incomplete types, escaping bound vars, trait impl signatures, public signatures, and macro expansions. Build signals include layout or HIR parent API changes.
