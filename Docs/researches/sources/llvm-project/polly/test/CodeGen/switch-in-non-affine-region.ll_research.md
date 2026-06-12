# Research: sources/llvm-project/polly/test/CodeGen/switch-in-non-affine-region.ll

## Purpose
`switch-in-non-affine-region.ll` is a Polly CodeGen LLVM IR regression test for region-based SCoP entry, exit, and partial-write code generation. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`. Source comments describe: void f(int *A, int N) { for (int i = 0; i < N; i++) if (A[i]) The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `f`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`, `%N`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `switch dispatch`, `signed remainder`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx`, `%arrayidx2`, `%arrayidx5`, `%A`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: Region entry and exit structure is central: the generated SCoP may have non-trivial internal blocks or multiple exits that must still reconnect correctly.

## Control Flow
The block graph begins at `entry` and visits `for.cond`, `for.body`, `if.then`, `sw.bb`, `sw.bb.3`, `sw.epilog`, `if.end`, `for.inc`. Loop/region-shaped labels include `for.cond`, `for.body`, `for.inc`, `for.end`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%cmp` to `%for.body` or `%for.end`; condition `%tobool` to `%if.end` or `%if.then`. Switch dispatch falls back to `%polly.stmt.sw.epilog`, `%sw.epilog`. PHI-carried values such as `%indvars.iv` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `polly.stmt.if.then:`, `%2 = trunc i64 %polly.indvar to i2`, `switch i32 %3, label %polly.stmt.sw.epilog [`, `i32 0, label %polly.stmt.sw.bb`, `i32 1, label %polly.stmt.sw.bb.3`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 7 CHECK line(s), 1 function definition(s), and 10 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
