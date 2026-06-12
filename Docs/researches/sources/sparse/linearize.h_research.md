# Research: sources/sparse/linearize.h

## Purpose
`linearize.h` defines sparse's linear IR data model and public construction/display APIs for pseudos, instructions, basic blocks, entrypoints, phi nodes, asm constraints, and multijump switch ranges.

## Important APIs/Data Structures
- `enum pseudo_type` distinguishes void, undef, phi, register, argument, symbol, and constant-value pseudos.
- `struct pseudo` stores pseudo number/type, users, identifier, symbol/definition/value union, and private data.
- `struct instruction` stores opcode, taint, size, containing BB, source position, result type, target pseudo, and opcode-specific union fields.
- `struct basic_block` stores position, generation, entrypoint, parent/child lists, instruction list, dominator data, liveness needs/defines, and temporary fields.
- `struct entrypoint` owns function symbol, symbols, memory accesses, basic blocks, active block, entry instruction, and dominator level count.
- Inline helpers add/list BBs, instructions, multijumps, pseudos, pseudo users, and manipulate BB lists.
- Public constructors and display APIs are declared for phis, pseudos, linearization, unssa, and IR printing.

## Control Flow
The header contains inline helpers for list insertion, pseudo use registration, phi linking, and terminator/reachability queries. Larger control flow lives in `linearize.c` and consumer passes.

## Dependencies
It includes `lib.h`, `allocate.h`, `token.h`, `opcode.h`, `parse.h`, `symbol.h`, and `ptrmap.h`, and declares allocators and pointer-map types.

## Integration Points
This is the shared contract for `linearize.c`, `flow.c`, `flowgraph.c`, `liveness.c`, `memops.c`, `ir.c`, `graph.c`, and optimizer/simplifier code. Any instruction union or pseudo semantic change requires all passes to be audited.

## Risks
The `struct instruction` union aliases fields such as `src`, `src1`, `cond`, and memory addresses by opcode convention; incorrect access by a pass can produce invalid IR. Pseudo users are manually maintained and must be updated whenever operands are replaced or killed. `bb_terminated()` assumes terminator opcode ranges stay correct.

## Test/Build Signals
Full sparse build is required after any layout change. IR dump/validation tests should cover every opcode family, pseudo type, phi linkage, BB parent/child lists, and use-list updates.
