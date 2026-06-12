# Research: sources/rust/compiler/rustc_ast_pretty/src/pprust/state/item.rs

## Purpose
This file implements item-level pretty-printing for `State`: crate items, associated items, foreign items, functions, constants/statics, type aliases, structs, enums, unions, impls, traits, use trees, visibility, where clauses, delegation items, and macro definitions.

## Important APIs and Data Structures
Key methods are `print_item`, `print_assoc_item`, `print_foreign_item`, `print_item_const`, `print_associated_type`, `print_fn_full`, `print_fn`, `print_visibility`, `print_impl_restriction`, `print_enum_def`, `print_struct`, `print_where_clause`, and `print_use_tree`. `DelegationKind` models delegation syntax variants. `visibility_qualified` combines a rendered visibility with a leading keyword.

## Control Flow
`print_item` performs comment and outer-attribute emission, annotation hooks, then matches `ItemKind`. It delegates bodies and expressions to `state.rs`/`expr.rs`, opens printer boxes for compound items, and handles loaded versus unloaded modules. Associated and foreign items follow similar match-on-kind control flow. Function printing decomposes into header, name, generics, parameters/return type, where clause, and optional body. Use-tree printing recursively formats simple, glob, nested, and renamed imports.

## Dependencies
The file depends on `rustc_ast` item, trait, impl, visibility, generics, and foreign item types; `rustc_span::Ident`; `itertools` position helpers; local `pp` boxes; `FixupContext`; and shared methods from `State`/`PrintState`.

## Integration Points
Crate printing in `state.rs` calls `print_item` for every crate item. Statement printing delegates embedded item statements back here. `expr.rs` is used for const bodies, discriminants, predicates, and inline body expressions. Attribute and macro helpers from `state.rs` are used for item attributes and macro definitions.

## Risks
Item syntax has many optional pieces whose order matters: visibility, safety, defaultness, generics, bounds, where clauses, body/semicolon choice, and define-opaque/EII metadata. Interface mode skips dummy-span items. Use-tree and delegation printing can produce invalid syntax if punctuation or grouping is wrong. Associated type where clauses are especially order-sensitive because both generic and after-where clauses may appear.

## Test/Build Signals
The listed `tests.rs` covers function and variant string rendering at a smoke-test level. Stronger signals would include round trips for all `ItemKind`, `AssocItemKind`, and `ForeignItemKind` variants, especially impl/trait bodies, associated type defaults, module forms, delegation syntax, and nested use trees.
