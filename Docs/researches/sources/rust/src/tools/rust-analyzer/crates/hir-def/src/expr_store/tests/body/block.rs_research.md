# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/tests/body/block.rs

## Purpose

`body/block.rs` tests block-local item and module resolution after body lowering. It focuses on block def maps, nested module scopes, imports inside blocks, macro items, extern prelude behavior, and visibility relationships within block modules.

## Important APIs and Data Structures

- The file uses `check_at` and `check_block_scopes_at` helpers from `super`.
- Fixtures embed cursor markers to choose the block/module where the def map is dumped.
- Expected output is provided by `expect_test::expect`.
- Coverage marks include macro statement and nested macro-item expansion paths.

## Control Flow

Each test builds a fixture, places the cursor in a function or nested block, asks the helper to dump the def map or block scopes at that position, and compares the textual output. The fixture patterns cover direct inner items, `use` trees, nested blocks, `super`/`self`, legacy and exported macros, macro-generated statements, and extern-prelude shadowing.

## Dependencies

The module depends on the body test harness, `expect_test`, macro expansion support, name-resolution def-map dumping, and block-scope computation from expression-store lowering.

## Integration Points

It validates the integration between lowered body blocks and the nameres def-map model. These tests are important for features that resolve paths from inside function bodies, including assists/imports, macro expansion, and inner item navigation.

## Risks

Block modules have different path semantics from normal modules; `super` must not accidentally resolve through a block module, and extern-prelude names can be shadowed locally. Macro expansion can create items or statements that must be added to the correct item tree. Visibility checks inside the same block def map have had regressions, so expected dumps encode nontrivial invariants.

## Test/Build Signals

Signals include passing tests for `inner_item_smoke`, crate/self/super imports, namespace merging, nested block/module scoping, legacy macro resolution, macro-export behavior, underscore imports, macro-generated item declarations, trailing-expression macro statements, extern prelude resolution, and extern prelude shadowing.
