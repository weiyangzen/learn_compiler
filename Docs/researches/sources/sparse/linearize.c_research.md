# Research: sources/sparse/linearize.c

## Purpose
`linearize.c` lowers evaluated/expanded AST statements and expressions into sparse's linear IR: entrypoints, basic blocks, instructions, pseudos, phi nodes, branches, switches, calls, memory operations, inline asm, and builtin-specific IR.

## Important APIs/Data Structures
- Public APIs include `linearize_symbol()`, `insert_select()`, phi/pseudo constructors (`alloc_phisrc()`, `alloc_phi()`, `alloc_phi_node()`, `insert_phi_node()`, `alloc_pseudo()`, `value_pseudo()`, `undef_pseudo()`), display helpers (`show_entry()`, `show_instruction()`, `show_bb()`, `show_pseudo()`, `show_label()`), and `init_linearized_builtins()`.
- Core structures come from `linearize.h`: `struct entrypoint`, `struct basic_block`, `struct instruction`, `struct pseudo`, `struct multijmp`, and asm rule/constraint lists.
- File-local `struct access_data` carries memory address, type, base type, and offset for loads/stores.
- Builtin lowering table maps selected builtins (`__builtin_fma`, `__builtin_isdigit`, `__builtin_unreachable`) to custom linearizers.

## Control Flow
`linearize_symbol()` checks for function symbols and calls `linearize_fn()`. A function entrypoint creates an entry BB, argument stores, linearizes the body through `linearize_statement()`, emits a return, then calls `optimize()` and `late_warnings()`. `linearize_statement()` dispatches declarations, expressions, asm, return, case/label/goto, compound, if, switch, and iterator statements. `linearize_expression()` dispatches AST expression kinds into constant pseudos, symbol addresses, calls, binops, logical CFG, compares, selects/conditionals, assignments, pre/post ops, casts, slices, and statement expressions. Conditional lowering allocates true/false/merge BBs and phi sources; switch lowering emits `OP_SWITCH` plus sorted `multijmp` ranges.

## Dependencies
This file depends on parser/evaluator expression and statement structures, opcode metadata, optimizer entry points, flow helpers, target type utilities, symbol/type helpers, and diagnostics. It also relies on allocation macros for instructions, entrypoints, BBs, pseudos, and asm rules.

## Integration Points
It is the bridge from AST to optimizer IR. `graph.c` and `obfuscate.c` call `linearize_symbol()`, `flow.c`, `flowgraph.c`, `liveness.c`, `memops.c`, and `ir.c` consume/mutate the IR it creates, and `opcode.c` provides opcode transformation metadata. `inline.c` influences `STMT_COMPOUND` nodes marked as inline calls, which lower to `OP_INLINED_CALL`.

## Risks
- CFG construction must keep parent/child lists, terminators, and active-block state consistent.
- Pseudo use lists are built at instruction creation; missed `use_pseudo()` calls break later DCE/liveness.
- Cast opcode selection is subtle across signed/unsigned, float, pointer, and void-pointer types.
- Bitfield load/store lowering must preserve base width, offsets, and packed behavior.
- Builtin custom lowering must match declared builtin argument shapes.

## Test/Build Signals
Key tests include IR dumps for expressions, casts, conditionals, logical short-circuiting, switches, loops, gotos/computed gotos, returns, bitfields, local initializers, inline asm, no-return calls, and builtins. Post-linearization optimizer runs, `late_warnings()`, and optional `ir_validate()` are strong regression signals.
