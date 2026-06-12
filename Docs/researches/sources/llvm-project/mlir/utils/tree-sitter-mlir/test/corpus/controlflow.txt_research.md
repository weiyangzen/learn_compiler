# Research: sources/llvm-project/mlir/utils/tree-sitter-mlir/test/corpus/controlflow.txt

## Purpose

This corpus file validates tree-sitter-mlir parsing for MLIR control-flow syntax. It covers branch-based control flow, structured control flow, affine control constructs, regions, blocks, successors, block arguments, and region terminators.

The file is a parser fixture: each named section presents MLIR input and the exact tree expected from the grammar.

## Important APIs/Data Structures

- Block structure nodes: `block`, `entry_block`, `block_label`, `block_arg_list`, `caret_id`, and `successor`.
- Operation structure nodes: `operation`, `op_result`, `custom_operation`, and dialect-specific nodes.
- Control dialect nodes: `cf_dialect` handles `cf.br`, `cf.cond_br`, `cf.switch`, and `cf.assert`-style successor forms when present in this corpus family.
- Structured control-flow nodes: `scf_dialect` covers `scf.for`, `scf.if`, `scf.index_switch`, `scf.parallel`, `scf.reduce`, `scf.while`, `scf.condition`, `scf.execute_region`, `scf.forall`, and `scf.forall.in_parallel`.
- Affine nodes: `affine_map`, affine set syntax, affine loop/if/yield forms, and attribute aliases used as bounds or constraints.
- Type/value nodes: `value_use`, `type`, `builtin_type`, `index_type`, `integer_type`, `float_type`, `memref_type`, and `tensor_type`.

## Control Flow

The corpus begins with explicit CFG syntax: `cf.cond_br` and `cf.br` target labeled blocks, pass values to block arguments, and parse comments interleaved with blocks. It then validates `cf.switch` with default and integer case labels.

The middle sections exercise structured regions:

- `scf.for` covers loop bounds, step values, `iter_args`, yielded values, and nested loops.
- `scf.if` covers result types, then/else regions, and multi-value `scf.yield`.
- `scf.index_switch` covers multiple `case` bodies plus `default`.
- `scf.parallel` and `scf.reduce` cover parallel induction variables, init values, nested reduction regions, and multi-result parsing.
- `scf.while` covers before/after regions, loop-carried values, `scf.condition`, unused arguments, and infinite-loop syntax.

The latter sections extend the same region model to affine constructs and newer SCF forms:

- `affine.for`, `affine.if`, `affine.yield`, and `affine.parallel` validate affine maps, sets, symbols, bounds, reductions, and yielded values.
- `scf.execute_region` verifies region-as-expression parsing with one and multiple results.
- `scf.forall` and `scf.forall.in_parallel` verify normalized and explicit bounds, shared outs, tensor inserts, and optional terminator forms.

## Dependencies

The file depends on tree-sitter corpus-test conventions and the local MLIR grammar rules for operations, blocks, successors, regions, attributes, builtin types, and dialect-specific pretty syntax.

The MLIR snippets reference the func, cf, scf, affine, arith, memref, tensor, and linalg-related syntactic spaces. These are parser dependencies only; the corpus does not require MLIR semantic verification or dialect registration.

## Integration Points

This fixture is a high-value integration point between generic MLIR region parsing and dialect-specific control-flow operation parsing. Grammar changes to block labels, successor operands, region bodies, terminators, affine maps/sets, or multi-result operation syntax should be checked against this file.

Editor tooling, syntax highlighting, folding, and structural queries depend on stable nodes from this corpus, especially `block`, `successor`, `region`, and dialect nodes for `cf`, `scf`, and `affine`.

## Risks

- Block labels and successor operands use similar `^bb` syntax in definitions and references; confusing `block_label` with `successor` would break navigation.
- SCF operations often contain nested regions with their own entry blocks and terminators, so recursive region parsing is a common regression point.
- Multi-result operations such as `scf.if`, `scf.parallel`, and `scf.execute_region` stress `op_result` and result type-list handling.
- Affine syntax introduces maps, sets, dimensions, and symbols that can be mistaken for generic attributes.
- Newer forms like `scf.forall.in_parallel` and elided terminators are syntax-sensitive and may lag behind upstream MLIR changes.

## Test/Build Signals

The direct signal is the tree-sitter corpus test for this file. Passing output requires exact tree matches for block, successor, region, SCF, CF, and affine constructs.

Useful failure triage is by section title: CFG branch failures usually indicate block/successor grammar issues, SCF failures point to nested region or result parsing, and affine failures point to affine map/set or bound syntax handling.
