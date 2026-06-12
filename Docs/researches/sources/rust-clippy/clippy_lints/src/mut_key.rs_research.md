# Research: sources/rust-clippy/clippy_lints/src/mut_key.rs

## Purpose
Implements `MUTABLE_KEY_TYPE`, warning when standard map/set key types contain interior mutability, which can break hashing or ordering invariants.

## Important APIs/Data Structures
`MutableKeyType` stores an `InteriorMut` analyzer configured to ignore user-configured interior mutability types and not follow pointers. It inspects function signatures and local variable types for `HashMap`, `BTreeMap`, `HashSet`, and `BTreeSet`.

## Control Flow
The pass checks item functions, inherent methods, trait methods, and locals. Function signatures are read from `fn_sig` and paired with HIR spans. `check_ty_` peels references, detects diagnostic collection types, extracts the key type, asks `InteriorMut` for a chain showing interior mutability, and emits notes explaining the containment path.

## Dependencies
The lint depends on Clippy configuration, `clippy_utils::ty::InteriorMut`, rustc type checking, diagnostic names for collections, trait method detection, and trimmed type formatting.

## Integration Points
It is constructed from `TyCtxt` and `Conf` and registered with `impl_lint_pass!`. It integrates with configuration through `ignore_interior_mutability`.

## Risks
The lint has known false positives when `Hash`/`Ord` implementations ignore the mutable fields and false negatives through raw pointers. It skips trait impl methods to avoid linting signatures dictated by traits.

## Test/Build Signals
Tests should cover each collection type, nested interior mutability chains, ignored configured types, references, function parameters/returns, locals, trait methods versus trait impl methods, wildcard locals, and raw pointer edge cases.
