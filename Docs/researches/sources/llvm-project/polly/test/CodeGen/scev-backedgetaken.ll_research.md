# Research: sources/llvm-project/polly/test/CodeGen/scev-backedgetaken.ll

## Purpose
`scev-backedgetaken.ll` is a Polly CodeGen LLVM IR regression test for ScalarEvolution expressions and their expansion/reuse by Polly. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. Source comments describe: llvm.org/PR48422 Use of ScalarEvolution in Codegen not possible because DominatorTree is not updated. The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `func`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%b`, `%p3`, `%d`.
- Important IR constructs: `PHI nodes`, `loads`, `GEP address calculations`, `conditional/unconditional branches`, `select expressions`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx25.us.le71.us`, `%arrayidx25.us.le.us.us`, `%scevgep`, `%d`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: ScalarEvolution expansion is central: expressions must be materialized in blocks that dominate their uses and remain valid after Polly rewrites the SCoP.

## Control Flow
The block graph begins at `entry` and visits `for.body.us.us`, `omp.inner.for.body.us63.us.preheader`, `omp.inner.for.body.us.us.us.preheader`, `omp.inner.for.cond.simd.if.end.loopexit_crit_edge.us.us`, `for.cond.cleanup.loopexit`. Loop/region-shaped labels include `for.body.us.us`, `omp.inner.for.body.us63.us.preheader`, `omp.inner.for.body.us.us.us.preheader`, `omp.inner.for.cond.simd.if.end.loopexit_crit_edge.us.us`, `for.cond.cleanup.loopexit`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%b` to `%omp.inner.for.body.us.us.us.preheader` or `%omp.inner.for.body.us63.us.preheader`; condition `%cmp.us.us` to `%for.body.us.us` or `%for.cond.cleanup.loopexit`. PHI-carried values such as `%e.062.us.us`, `%conv27.lcssa.us.us` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK-LABEL`, `CHECK` prefixes and samples expected output such as `polly.stmt.omp.inner.for.body.us.us.us.preheader:`, `load i32, ptr %scevgep, align 4, !alias.scope !2, !noalias !5`, `!3 = distinct !{!3, !4, !"polly.alias.scope.MemRef_d"}`, `!4 = distinct !{!4, !"polly.alias.scope.domain"}`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 9 CHECK line(s), 1 function definition(s), and 6 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
