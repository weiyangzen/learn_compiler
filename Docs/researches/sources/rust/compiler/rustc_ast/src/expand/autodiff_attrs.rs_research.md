# Research: sources/rust/compiler/rustc_ast/src/expand/autodiff_attrs.rs

## Purpose

`expand/autodiff_attrs.rs` defines the syntax-level mode and activity enums for Rust autodiff attributes backed by Enzyme, plus validation and string conversion helpers used while parsing and checking user-facing `#[autodiff(...)]` metadata.

## Important APIs and Data Structures

- `DiffMode` variants: `Error`, `Source`, `Forward`, and `Reverse`.
- `DiffActivity` variants model input/output differentiation behavior: `None`, `Const`, `Active`, `ActiveOnly`, `Dual`, `Dualv`, `DualOnly`, `DualvOnly`, `Duplicated`, `DuplicatedOnly`, and internal `FakeActivitySize`.
- `DiffMode::all_modes` and `DiffActivity::all_activities` expose accepted user-facing symbols.
- `is_rev`, `is_fwd`, and `is_dual_or_const` provide classification helpers.
- `valid_ret_activity`, `valid_ty_for_activity`, and `valid_input_activity` encode syntactic validation rules.
- `Display` and `FromStr` implementations convert between enum values and attribute strings.

## Control Flow

Validation branches first by differentiation mode, then by activity. Forward mode accepts dual-like and const activities; reverse mode accepts active/duplicated/const activities depending on input or return position. `valid_ty_for_activity` handles pointer/reference requirements for duplicated activity and currently allows scalar active cases broadly because type aliases cannot be resolved here. `FromStr` maps exact capitalized spellings to enum variants.

## Dependencies

The module imports `Symbol` and `sym` from `rustc_span`, derives encode/decode/stable hash traits via `crate::expand` re-exports, and uses AST `Ty`/`TyKind` for syntactic type validation.

## Integration Points

Autodiff attribute parsing, macro expansion, and later Enzyme lowering use these enums as the shared contract for mode and activity metadata. The helpers protect earlier phases from accepting obviously invalid combinations before type checking or backend lowering.

## Risks

Validation is intentionally syntactic and admits cases that type aliases or semantic type information could later reject. `FakeActivitySize` is displayable but not parsed from strings and is absent from `all_activities`, so it is internal-only. Mode/activity names are exact and user-facing; spelling changes would break attribute compatibility. Several comments describe higher-order derivative and Enzyme limitations that may require broader design changes.

## Test and Build Signals

Good signals include parser/expansion tests for each accepted mode/activity spelling, invalid combination diagnostics, forward and reverse autodiff lowering tests, and tests for pointer/ref duplicated activities. Build derives ensure the enums remain serializable and stable-hashable.
