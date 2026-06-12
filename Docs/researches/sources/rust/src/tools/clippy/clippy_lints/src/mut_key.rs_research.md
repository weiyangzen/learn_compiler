# Research: sources/rust/src/tools/clippy/clippy_lints/src/mut_key.rs

## Purpose
Implements `MUTABLE_KEY_TYPE`, warning when maps or sets use key types with interior mutability.

## Important APIs/Data Structures
`MutableKeyType` stores an `InteriorMut` analyzer configured with ignored interior-mutability paths. It inspects function signatures, trait items, inherent methods, and local bindings. `check_ty_` looks for diagnostic collection types and checks their first type argument.

## Control Flow
Function, impl item, and trait item callbacks pass input and output types to `check_ty_`. Local bindings are checked unless the pattern is `_`. If the type is `HashMap`, `BTreeMap`, `HashSet`, or `BTreeSet`, the key type is scanned for interior mutability and notes are emitted for the containment chain.

## Dependencies
Uses Clippy type utilities, config, rustc type signatures, diagnostic item names, HIR declarations, `trait_ref_of_method`, and formatted type printing.

## Integration Points
Constructed with `TyCtxt` and `Conf`; registered via `impl_lint_pass!(MutableKeyType<'_> => [MUTABLE_KEY_TYPE])`.

## Risks
Known false positives occur when `Hash`/`Ord` ignores mutable fields. Raw pointers are not followed. Generic types may be skipped or ambiguous because immutability cannot be guaranteed for unknown substitutions.

## Test/Build Signals
Tests should cover standard maps/sets, nested interior mutability, ignored configured types, references, function inputs/outputs, locals, trait methods, inherent methods, trait impl methods skipped as appropriate, raw pointers, and custom collections.
