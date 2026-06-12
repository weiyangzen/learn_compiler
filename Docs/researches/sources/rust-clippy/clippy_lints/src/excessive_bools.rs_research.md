# Research: sources/rust-clippy/clippy_lints/src/excessive_bools.rs

**Purpose:** Implements `FN_PARAMS_EXCESSIVE_BOOLS` and `STRUCT_EXCESSIVE_BOOLS`, warning when configured thresholds for boolean-heavy APIs or structs are exceeded.

**Important APIs/Data Structures:** `ExcessiveBools` stores `max_struct_bools` and `max_fn_params_bools`. Helper `has_n_bools` counts bool types by decrementing a threshold until overflow. `check_fn_decl` emits parameter diagnostics.

**Control Flow:** `check_item` inspects structs with more fields than the threshold, enough bool fields, no `repr` attribute, and no macro expansion. `check_trait_item` checks required Rust-ABI trait functions. `check_fn` checks Rust-ABI functions and inherent methods, skipping trait impl methods.

**Dependencies:** Uses Clippy config, type helpers `is_bool`, `has_repr_attr`, `get_parent_as_impl`, rustc HIR item/function APIs, and ABI information.

**Integration Points:** Thresholds come from Clippy configuration. The lint avoids trait impl methods because their signatures are constrained by the trait.

**Risks:** It is a design-style heuristic and may flag legitimate compact data structures unless `repr` or configuration suppresses it.

**Test/Build Signals:** Tests should cover structs, free functions, trait required functions, trait impl methods, extern ABI, repr structs, threshold boundaries, and macro expansions.
