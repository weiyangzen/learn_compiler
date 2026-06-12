# Research: sources/sparse/graph.c

## Purpose
`graph.c` is a standalone sparse client that emits a Graphviz DOT call/control-flow graph for parsed and linearized C files. It draws per-function subgraphs, basic-block edges, load/store annotations, return markers, and call edges.

## Important APIs/Data Structures
- `main()` initializes sparse, parses files, expands symbols, linearizes functions, and prints `digraph call_graph`.
- `graph_ep()` emits one subgraph per `entrypoint`, using basic blocks, instructions, child edges, and stream/function metadata.
- `graph_calls()` emits internal or external call edges by scanning `OP_CALL` instructions.
- Uses `struct entrypoint`, `struct basic_block`, `struct instruction`, `struct symbol`, `PSEUDO_SYM`, and opcodes from `linearize.h`.

## Control Flow
The program first calls `sparse_initialize()` and then iterates each input file with `sparse(file)`. For each file symbol, it calls `expand_symbol()` and `linearize_symbol()`. It then emits function subgraphs and intra-file calls, accumulates all symbols, and finally emits inter-file calls before closing the DOT graph.

## Dependencies
It depends on sparse front-end and IR headers: `lib.h`, `allocate.h`, `token.h`, `parse.h`, `symbol.h`, `expression.h`, and `linearize.h`, plus standard I/O/string/unistd/fcntl headers.

## Integration Points
This is an executable client of the sparse library, not a core pass. It relies on `linearize_symbol()` populating `sym->ep` and on instruction opcodes for loads, stores, returns, and calls. The gvpr scripts in `sources/sparse/gvpr` can post-process DOT output.

## Risks
The call graph only resolves direct `PSEUDO_SYM` callees and uses symbol identifier chains to find definitions, so indirect calls and ambiguous symbols are incomplete. DOT output embeds raw pointer-derived node IDs, making it process-specific. `graph_calls()` assumes call function pseudos have usable symbol/type data.

## Test/Build Signals
Build the graph client with sparse objects, then run it on small C files with local calls, external calls, loads/stores, returns, and multiple input files. DOT syntax validity and Graphviz rendering are key signals.
