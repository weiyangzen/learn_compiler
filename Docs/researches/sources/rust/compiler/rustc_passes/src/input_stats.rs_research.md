# Research: sources/rust/compiler/rustc_passes/src/input_stats.rs

## Purpose
This file implements `-Zinput-stats` style reporting for post-expansion AST and HIR. It approximates memory footprint by counting selected node types and multiplying counts by `size_of_val` for representative node values.

## Important APIs/data structures
`NodeStats` stores count and item size; `Node` stores top-level stats and per-variant subnode stats. `StatCollector` holds optional `TyCtxt`, node maps, and a `seen` set of HIR IDs to avoid double-counting. Public entry points are `print_hir_stats` and `print_ast_stats`. The `record_variants!` macro reduces boilerplate for enum-kind visitors.

## Control flow
`print_hir_stats` walks the top-level HIR module and HIR attributes; `print_ast_stats` walks the AST crate. Visitor methods record only nodes that are usually allocated independently, such as expressions, patterns, statements, items, bodies, generics, attributes, inline asm, and assorted references. HIR nested-item hooks explicitly load nested HIR through `TyCtxt`. `print` sorts nodes by accumulated size, formats total size/count and per-variant breakdowns, and emits one string with `eprint!` to reduce interleaving.

## Dependencies
The file depends on AST and HIR visitor traits, `TyCtxt` HIR accessors, `FxHashMap`, `FxHashSet`, spans, local definition IDs, and `usize_with_underscores` formatting.

## Integration points
Other compiler driver code can call `print_hir_stats` or `print_ast_stats` when the corresponding unstable option is enabled. The output is diagnostic/profiling text, not a query result.

## Risks
The numbers are approximations by design: some inline nodes are skipped, some path/generic structures may be double-counted, and types without visitor hooks cannot be measured. Visitor updates are needed when AST or HIR enums gain variants. The HIR visitor has a duplicated `GenericArg::Infer` match arm, which is harmless only if unreachable patterns remain accepted in this context.

## Test/build signals
Build signals are exhaustive matches compiling after AST/HIR shape changes. Runtime signals are stable, readable `ast-stats` and `hir-stats` output on representative crates. This file is most likely covered indirectly by compiler bootstrap and option-driven smoke tests.
