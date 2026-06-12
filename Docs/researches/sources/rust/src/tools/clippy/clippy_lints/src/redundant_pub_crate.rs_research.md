# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_pub_crate.rs

## Purpose
Implements `REDUNDANT_PUB_CRATE`, warning when `pub(crate)` appears inside private modules where crate-wide visibility is not actually achieved.

## Important APIs/Data Structures
`RedundantPubCrate` maintains an `is_exported` stack for nested modules. `is_ignorable_export` skips macro exports and list-stem imports.

## Control Flow
`check_item` compares item visibility against `Restricted(CRATE_DEF_ID)`, effective visibility, current module export state, and macro status. For modules it pushes export state; `check_item_post` pops it.

## Dependencies
Uses rustc effective visibility, HIR item kinds, definition kinds, source maps, and Clippy diagnostics.

## Integration Points
Registered with `impl_lint_pass`. It integrates with rustc's visibility model and module traversal callbacks.

## Risks
Correctness depends on balanced module stack state and accurate effective visibility. Macro exports and import list stems need exclusion to avoid noisy or invalid suggestions.

## Test/Build Signals
Tests should cover private/public nested modules, exported items, `pub(crate)` use items, macro exports, list stems, external macros, and nested module stack balance.
