# Research: sources/rust/library/core/src/internal_macros.rs

## Purpose

`internal_macros.rs` contains small macros used inside `core` to generate repetitive trait impls for reference operators and named zero-sized function objects.

## Important APIs and Data Structures

- `forward_ref_unop!` implements unary operator traits for `&T` by dereferencing and forwarding to `T`.
- `forward_ref_binop!` implements binary operator traits for `&T op U`, `T op &U`, and `&T op &U`.
- `forward_ref_op_assign!` implements assignment operator traits for `T op= &U`.
- `impl_fn_for_zst!` defines a named zero-sized struct and implements `Fn`, `FnMut`, and `FnOnce`.

## Control Flow

The forwarding macros expand to const trait impls that copy dereferenced operands and call the base trait method. The function-object macro emits a struct plus three call trait impls; `FnMut` and `FnOnce` delegate to `Fn`.

## Dependencies

The macros assume operator traits and call traits are in scope at expansion sites. They rely on copyable operands, `extern "rust-call"`, const trait impl support, and caller-provided stability/feature attributes.

## Integration Points

These macros are reused by primitive/operator modules in `core` to avoid hand-writing reference forwarding impls and internal function object types.

## Risks

The macros encode assumptions that operands can be copied by dereference. Applying them to non-`Copy` types would move out of a reference and fail or be invalid. `#[track_caller]` forwarding must preserve panic locations for operator methods. Call trait impls are low-level and depend on Rust call ABI details.

## Test and Build Signals

Signals include builds of all macro expansion sites, operator trait tests for owned/reference combinations, const trait impl checks, and call trait behavior tests for generated zero-sized function types.
