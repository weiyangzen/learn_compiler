# Research: sources/llvm-project/polly/test/CodeGen/two-scops-in-row-invalidate-scevs.ll

## Purpose
`two-scops-in-row-invalidate-scevs.ll` is a Polly CodeGen LLVM IR regression test for ScalarEvolution expressions and their expansion/reuse by Polly. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `func`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%p`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%counters`, `%arrayidx123`, `%arrayidx142`, `%p`, `%lenCounters`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: ScalarEvolution expansion is central: expressions must be materialized in blocks that dominate their uses and remain valid after Polly rewrites the SCoP.

## Control Flow
The block graph begins at `entry` and visits `for.cond`, `for.body15`, `for.end22`, `for.end44`, `if.then50`, `if.end67`, `do.body`, `cond.end109`. Loop/region-shaped labels include `for.cond`, `for.body15`, `for.end22`, `for.end44`, `do.body`, `cond.end109`, `for.cond201`, `for.body204`, plus 1 more, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `false` to `%for.body15` or `%for.end22`; condition `false` to `%for.body15` or `%for.end22`; condition `undef` to `%if.then50` or `%if.end67`. PHI-carried values such as `%num.0`, `%num.0.merge`, `%e.0` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK-LABEL`, `CHECK` prefixes and samples expected output such as `%num.0 = phi i32 [ %add, %for.body15 ], [ 0, %for.cond.pre_entry_bb ]`, `polly.merge_new_and_old:`, `%num.0.merge = phi i32 [ %num.0.final_reload, %polly.exiting ], [ %num.0, %for.end22 ]`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 6 CHECK line(s), 1 function definition(s), and 14 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
