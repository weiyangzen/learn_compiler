# Research: sources/rust/compiler/rustc_lint/src/early.rs

## Purpose

`early.rs` implements the AST traversal engine for early lint passes. Early lints run after macro expansion and name resolution but before lowering to HIR, making them suitable for syntactic checks.

## Important APIs/Data Structures

`EarlyContextAndPass` pairs an `EarlyContext` with a concrete `EarlyLintPass`. `RuntimeCombinedEarlyLintPass` dispatches callbacks to a runtime list of early pass objects. `EarlyCheckNode` abstracts over checking a full crate or a loaded module. `check_ast_node` is the public orchestration entry point, and `check_ast_node_inner` performs the traversal and buffered-lint validation.

## Control Flow

Traversal is implemented through `ast_visit::Visitor` for `EarlyContextAndPass`. Each visitor method generally pushes lint attributes for that node, invokes pre-walk `check_*` callbacks, walks children, then invokes post callbacks where available. `check_id` drains buffered early lints for AST node ids and emits them through `EarlyContext`. `check_ast_node` constructs `EarlyContext`, chooses pre-expansion or normal early pass factories from `LintStore`, appends built-in lints, and either runs the built-in pass directly or a runtime combined pass.

## Dependencies

The file depends on `rustc_ast` visitor infrastructure, `LintLevelsBuilder` through `EarlyContext`, `LintStore` pass factories, `rustc_errors::LintBuffer`, `rustc_feature::Features`, registered tool metadata, and `DiagAndSess` for buffered diagnostics.

## Integration Points

Concrete early lints from `builtin.rs` and other modules are executed through this traversal. Lint attributes are pushed and popped here, so lint-level scoping and buffered emission depend on this control flow. `crate::early_lint_methods!` generates the callback fan-out for runtime combined passes.

## Risks

Attribute scope handling is subtle: pushing or popping at the wrong node can change which `allow`, `warn`, `deny`, or `expect` applies. Buffered lint ids must correspond to visited nodes; otherwise the final assertion treats leftovers as a compiler bug unless previous errors occurred.

## Test/Build Signals

Signals include early-lint UI tests, attribute scoping tests, macro expansion tests, pre-expansion pass behavior, and compiler assertions for unprocessed buffered lints. Any traversal change should be checked against many syntactic lint suites.
