# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SCCPSolver.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SCCPSolver.cpp`
Purpose: implementation of the SCCP dataflow solver plus IR simplification helpers, tracking executable blocks/edges and value lattices for scalars, structs, globals, returns, and arguments.

Important symbols/configuration: `ValueLatticeElement` is the core abstract state; `SCCPInstVisitor` owns block worklists, instruction worklists, feasible-edge tracking, predicate info, tracked returns/globals, and invalidation. Notable helpers are `simplifyInstsInBlock()`, `removeNonFeasibleEdges()`, `inferReturnAttributes()`, `inferArgAttributes()`, `replaceSignedInst()`, `refineInstruction()`, and `simplifyInstruction()`. `MaxNumRangeExtensions` caps widening aggressiveness.

Dependencies/integration: ties together constant folding, `InstructionSimplify`, `ValueTracking`, `PredicateInfo`, target library info, and CFG mutation via `DomTreeUpdater`. It supports interprocedural tracking of returns and incoming arguments, specialization invalidation, and metadata-derived facts (`range`, `nonnull`, call attributes).

Risks: lattice invalidation after specialization is subtle; unknown/undef handling intentionally delays commitment and later resolves by marking leftover unknowns overdefined; struct tracking is partial and avoids nested-struct precision; call handling falls back aggressively unless callees are tracked or foldable. Temporary predicate SSA copies must be removed with `removeSSACopies()`.

Study notes: this file contains both the solver and post-solve canonicalization helpers. The executable-edge model is central: PHIs only consider feasible incoming edges, and `removeNonFeasibleEdges()` can structurally prune CFG afterward.
