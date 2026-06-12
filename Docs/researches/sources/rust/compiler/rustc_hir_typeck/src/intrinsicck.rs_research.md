# Research: sources/rust/compiler/rustc_hir_typeck/src/intrinsicck.rs

## Purpose

`intrinsicck.rs` performs post-typeck validation for intrinsic operations that require fully known layout-like information, currently focused on `transmute`. It verifies that source and target types have the same size or produces precise diagnostics for different or dependently-sized types.

## Important APIs and Data Structures

- `check_transmutes()` is the query provider entry point for a body owner.
- `check_transmute()` validates one recorded `(from, to, hir_id)` transmute.
- `unpack_option_like()` peels simple two-variant, non-`repr(C)`/integer-repr option-like ADTs to improve function-pointer diagnostics.
- `skeleton_string()` renders `SizeSkeleton` or `LayoutError` results into user-facing size notes.
- Core data structures are `Ty`, `TyCtxt`, `TypingEnv`, `SizeSkeleton`, `LayoutError`, and `VariantIdx`.

## Control Flow

`check_transmutes()` asserts it is running on a typeck root, obtains `TypeckResults`, skips validation if typeck was already tainted by errors, builds the post-analysis typing environment, and iterates `typeck_results.transmutes_to_check`.

For each transmute, `check_transmute()` normalizes both types with erased regions. If normalization fails, it creates an error type tied to the transmute span. Equal normalized types are accepted because they only differ in lifetimes or regions. Otherwise, the code computes `SizeSkeleton` for both sides. Equal skeleton sizes pass. A special case reports E0591 for transmuting zero-sized function definitions or option-like function definitions to a pointer-sized target and suggests using `as` casting. All other failures produce E0512 with notes describing the source and target sizes or layout errors.

## Dependencies

The file depends on layout size skeleton computation, ABI primitive pointer sizing, ADT variant metadata, typing environments, HIR spans, and rustc diagnostic error codes E0512 and E0591. It is wired as a query provider from `lib.rs`.

## Integration Points

Earlier type checking records transmutes that need size validation in `TypeckResults::transmutes_to_check`. `provide()` in `lib.rs` installs `intrinsicck::check_transmutes` as the query implementation. The validation runs after normal type checking so generic normalization and type errors have already been considered.

## Risks

The check must avoid misleading follow-up errors when the body is already tainted, hence the early return. Normalization can encounter non-well-formed types, so the code degrades to an error type instead of panicking. Size skeletons intentionally support dependently-sized or too-generic diagnostics; changing that logic can make transmute either too permissive or too noisy. The option-like unpacking heuristic must avoid `repr(C)` or explicit integer repr ADTs because layout assumptions differ.

## Test and Build Signals

Signals include UI tests for valid same-size transmutes, lifetime-only transmutes, different-sized types, generic/dependently-sized transmutes, function-item-to-pointer diagnostics, option-like function-item cases, and malformed prior type errors that should suppress transmute follow-up diagnostics. Build signals are the `check_transmutes` provider compiling with current layout APIs.
