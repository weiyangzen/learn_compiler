# Research: sources/llvm-project/llvm/unittests/Frontend/OpenMPDecompositionTest.cpp

Source group: `group-007244-73d5bacb14df`
Grouped report: `Docs/researches/groups/group-007244-73d5bacb14df_research.md`

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPDecompositionTest.cpp`
- Purpose: extensive semantic tests for decomposing combined/composite OpenMP directives into leaf directives and redistributing clauses according to OpenMP 5.2 rules, plus error reporting for invalid distributions.
- Important symbols: local mock AST layer (`TypeTy`, `ExprTy`, `IdTy`, `ObjectT` specialization), huge alias set for `tomp::clause::*`, `ConstructDecompositionT`, `DirectiveWithClauses`, `StringifyClause`, `stringify` overloads, `red::makeOp`, `OpenMPDecompositionTest`.
- Dependencies: `ClauseT.h`, `ConstructDecompositionT.h`, `OMP.h`, various ADT helpers, `gtest`; relies on template-based TOMP clause model rather than Clang AST.
- Integration role: this is the main executable specification for clause propagation rules such as `private`, `firstprivate`, `lastprivate`, `allocate`, `reduction`, `if`, `linear`, and `nowait`, including fallback insertion of `shared`, `map(tofrom)`, and modifier handling.
- Risks: stringified expectations are dense and policy-heavy, so spec or formatting changes can trigger large updates; one test explicitly notes duplicated `shared` emission as a known imperfection; the helper `Helper` returns no base objects/iter vars, so some aliasing/iterator-specific behaviors are intentionally not exercised.
- Study notes: the file is organized by clause family with standard citations from the spec; read comments before each block, then compare expected directive strings to understand redistribution rules and failure modes.
