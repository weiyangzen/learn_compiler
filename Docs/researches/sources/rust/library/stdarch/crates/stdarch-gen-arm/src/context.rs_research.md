# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/context.rs

## Purpose

`context.rs` defines the global, group, and local state used while expanding intrinsic specifications into concrete generated functions. It resolves type and substitution wildcards, tracks variables visible to expression builders, stores LLVM links seen within a group, and converts constraints into static assertion expressions.

## Important APIs/Data Structures

- `ArchitectureSettings` describes one target architecture and LLVM prefix.
- `GlobalContext` stores architecture settings and global switches such as `uses_neon_types`, `auto_big_endian`, `auto_llvm_sign_conversion`, and `generate_load_store_tests`.
- `GroupContext` maps resolved LLVM link names to the `InputSet` that generated them, allowing later variants to defer to existing links.
- `VariableType` distinguishes function arguments from internal generated variables.
- `LocalContext` holds the concrete `Signature`, active `InputSet`, wildcard substitutions, and variable table for one generated variant.
- `Context<'ctx>` bundles mutable local and group contexts with immutable global context.
- `make_assertion_from_constraint()` converts built constraints into `static_assert` or `static_assert_range` macro expressions.

## Control Flow

Variant generation creates a `LocalContext` from the selected input set and original intrinsic. Wildstring and type builders then call `provide_type_wildcard()` and `provide_substitution_wildcard()` whenever they encounter placeholders. Type wildcards are resolved from the active `InputSet`; SVE, NEON, predicate, max-predicate, and scaled vector forms are constructed from the selected base type.

Constraints are first built in `intrinsic.rs`, then converted by `make_assertion_from_constraint()` into macro expressions prepended to the intrinsic body. Predicate form and `_n` variant operand discovery are helper scans over the active input set.

## Dependencies

The file depends on `InputSet` and `InputType`, `Intrinsic`, `Signature`, `Constraint`, `Expression`, `PredicateForm`, `TypeKind`, wildcard definitions, type representation helpers, and `SizeMatchable` ranges. It also uses `itertools` for formatting disjunctions in `AnyI32` constraints.

## Integration Points

All listed generator files use this context layer. `expression.rs` uses variable tracking and LLVM-link substitutions; `intrinsic.rs` mutates contexts while building variants; `assert_instr.rs` expands assertion wildstrings against the local context; `input.rs` supplies the input sets that drive wildcard resolution.

## Risks

Wildcard resolution is central and failure-prone when a spec uses ambiguous indexed and unindexed type placeholders. `InputSet::typekind()` has strict rules around single-type versus indexed lookups, so incorrect spec shape can produce "wildcard not found" or predicate inference errors. `SizeMinusOne` parses type size as `i32`, which assumes the type metadata renders numerically. The constraint-to-assertion conversion for lane limits depends on correct SVE and vector register bit constants.

## Test/Build Signals

Signals include successful expansion of specs with SVE, NEON, predicate, max-predicate, scaled, and custom substitution wildcards. Constraint-heavy intrinsics should emit valid static assertion macros. There is no local unit-test module in this file; coverage comes from generator integration tests and the unit tests in `input.rs` and `intrinsic.rs` that indirectly exercise context behavior.
