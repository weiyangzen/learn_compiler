# Research: sources/llvm-project/polly/test/CodeGen/scev-division-invariant-load.ll

## Purpose
`scev-division-invariant-load.ll` is a Polly CodeGen LLVM IR regression test for ScalarEvolution expressions and their expansion/reuse by Polly. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s`. Source comments describe: Check that we generate valid code as we did not use the preloaded value of %tmp1 for the access function of the preloaded %tmp4. ModuleID = 'bug.ll' The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `dpb_split_field`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%fs`.
- Important IR constructs: `PHI nodes`, `loads`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `multiplication`.
- Memory/scalar references observed in loads, stores, or GEPs: `%size_x551`, `%mb_field566`, `%arrayidx567`, `%frame`, `%tmp`, `%tmp3`, `%fs`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`.
- File-specific note: ScalarEvolution expansion is central: expressions must be materialized in blocks that dominate their uses and remain valid after Polly rewrites the SCoP.

## Control Flow
The block graph begins at `entry` and visits `for.body544`, `land.lhs.true563`, `if.then570`, `if.end908`, `for.inc912`. Loop/region-shaped labels include `for.body544`, `for.inc912`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%tobool569` to `%if.end908` or `%if.then570`; condition `undef` to `%for.body544` or `%for.inc912`. PHI-carried values such as `%indvars.iv87`, `%tmp`, `%tmp6` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- No explicit FileCheck patterns are embedded; the test is mainly a crash/no-crash or pass-existence signal.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 0 CHECK line(s), 1 function definition(s), and 6 labeled block(s).
- Because explicit CHECK patterns are absent, the most important signal is that the Polly pass pipeline completes without crashing or assertion failure.
