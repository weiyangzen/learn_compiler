# Research: sources/rust/compiler/rustc_mir_transform/src/check_const_item_mutation.rs

## Purpose
This MIR lint reports mutation-like uses of const items, especially assigning to fields of a const temporary or taking mutable borrows of const item values that may be used as a method receiver.

## Important APIs/data structures
`CheckConstItemMutation` implements `MirLint`. `ConstMutationChecker` is a MIR `Visitor` that tracks the current assignment target in `target_local`. It recognizes const item locals through `LocalInfo::ConstRef`, emits `CONST_ITEM_MUTATION`, and uses error payloads from `crate::errors::ConstMutate`.

## Control flow
The visitor scans assignments. If an assignment writes to a projection of a const item local and that const item has no destructor, it emits a `Modify` lint unless the place projection dereferences away from the const temporary. It also records the assignment LHS local while visiting the rvalue. When it sees a mutable reference to a const item, it optionally checks whether the assigned reference local is then used as the `self` parameter in a method call, emitting a `MutBorrow` lint with method-call context when applicable.

## Dependencies
The lint depends on MIR local metadata, HIR lint roots from source scopes, span queries for const items and methods, `type_of` for destructor checks, and helper logic later in the same module for recognizing self calls.

## Integration points
It runs as a lint over MIR after const references have been represented as locals. It intentionally suppresses field-assignment warnings for const items whose ADT has a destructor, because mutations may be observed by drop glue, and it avoids linting places that dereference out of the const temporary.

## Risks
The destructor exception only checks ADT destructors and has FIXME notes about `needs_drop` and field destructors, so some observable cases may be approximated. The method-call pattern relies on local assignment shape and terminator structure; unusual MIR could miss the more specific diagnostic. Lint-root extraction assumes crate-local source-scope data.

## Test/build signals
UI tests should cover direct const field assignment, mutable borrowing, method calls through mutable const temporaries, consts with destructors, dereferenced const pointers or arrays, and hard-error direct const reassignment. Diagnostics should point at the use span and mention the const item span.
