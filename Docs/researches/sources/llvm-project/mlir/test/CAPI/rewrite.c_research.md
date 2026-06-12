# Research: sources/llvm-project/mlir/test/CAPI/rewrite.c

Purpose
This regression test exercises the MLIR C API facade over `RewriterBase` and greedy rewrite driver configuration.

Important APIs/data structures
It uses `MlirRewriterBase`, `MlirGreedyRewriteDriverConfig`, `MlirOperation`, `MlirBlock`, `MlirRegion`, and `MlirValue`. Covered APIs include insertion point setters, create/clone/inline/merge helpers, erase/move operations, use replacement APIs, op modification transactions, and greedy config getters/setters.

Control flow
`main` enables unregistered dialects, loads builtin, and executes scenario tests over small parsed modules. Each scenario obtains handles to operations, blocks, regions, and values, mutates the IR through a rewriter, dumps the module, and relies on `FileCheck` for structural output.

Dependencies
The file depends on `mlir-c/Rewrite.h`, builtin types, and core IR C APIs.

Integration points
It validates that the C wrapper preserves the semantics of C++ rewriter operations and is built/run through `mlir-capi-rewrite-test`.

Risks
Many tests use unregistered operations, so failures may come from parser/printer assumptions as well as rewriting. Handle sequencing is positional and can break if the seed IR changes.

Test/build signals
`CHECK` blocks verify operation order, block creation and movement, replacement results, erased entities, modified operands, use-rewrite scoping, and greedy driver configuration values.
