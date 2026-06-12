# Research: sources/rust/compiler/rustc_const_eval/src/util/check_validity_requirement.rs

## Purpose

`check_validity_requirement.rs` answers compiler queries about whether a type can be safely treated as inhabited, zero-initializable, or uninitialized under strict Rust validity or lax LLVM-UB-oriented rules.

## Important APIs/Data Structures

- `check_validity_requirement` is the query entrypoint over `ValidityRequirement` and a pseudo-canonical type input.
- `check_validity_requirement_strict` materializes an interpreter allocation and calls full validity checking.
- `check_validity_requirement_lax` analyzes layout backend representation and fields for mitigation-oriented raw initialization.
- `validate_scalar_in_layout` writes a scalar into an allocated value and validates it.

## Control Flow

The entrypoint first computes layout and handles `Inhabited` directly. For `Uninit` or when `strict_init_checks` is enabled, the strict path allocates storage, writes zero bytes for zero-init checks, then calls `validate_operand` non-recursively. Otherwise the lax path checks scalar valid ranges for zero or `0x01` fills, rejects uninhabited layouts, applies special reference/box dereferenceability and alignment attribute checks, and recursively descends into arbitrary fields while skipping arrays/unions where LLVM cannot observe invalid hidden values.

## Dependencies

It depends on type layout APIs (`LayoutCx`, `TyAndLayout`, `ValidityRequirement`), `rustc_abi` backend representations and scalar ranges, compile-time interpreter construction, and `with_no_trimmed_paths` to keep validation output consistent when strict checking formats errors internally.

## Integration Points

The provider is registered from `lib.rs` as `check_validity_requirement`, and `validate_scalar_in_layout` is exposed through rustc hooks for scalar validity checks.

## Risks

The lax path deliberately accepts some Rust-UB cases to avoid claiming LLVM miscompilation risk. That distinction must remain clear or diagnostics/lints can become unsound. Strict mode is intentionally slower and formats discarded validation errors.

## Test/Build Signals

Signals include tests for `mem::zeroed`, `MaybeUninit`, uninhabited types, references/boxes with invalid raw initialization, scalar niche ranges, and `-Zstrict-init-checks` behavior.
