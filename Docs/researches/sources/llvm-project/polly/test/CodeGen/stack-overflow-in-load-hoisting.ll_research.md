# Research: sources/llvm-project/polly/test/CodeGen/stack-overflow-in-load-hoisting.ll

## Purpose
`stack-overflow-in-load-hoisting.ll` is a Polly CodeGen LLVM IR regression test for load-hoisting recursion and stack-safety regression behavior. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -verify-dom-info '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s | FileCheck %s`. Source comments describe: This caused an infinite recursion during invariant load hoisting at some point. Check it does not and we add a "false" runtime check. Function Attrs: nounwind ssp The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `fade`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%s`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `multiplication`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx4`, `%h`, `%outpicref`, `%tmp2`, `%w`, `%arrayidx54`, `%d.050`, `%s`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `-polly-invariant-load-hoisting=true`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.cond.12.preheader.lr.ph`, `for.body.14.lr.ph`, `for.body.14`, `for.end`, `if.end.loopexit`, `if.end`. Loop/region-shaped labels include `for.cond.12.preheader.lr.ph`, `for.body.14.lr.ph`, `for.body.14`, `for.end`, `if.end.loopexit`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `false` to `%polly.start` or `%for.body.14.lr.ph`; condition `%cmp13` to `%for.body.14` or `%for.end`; condition `%cmp` to `%for.body.14.lr.ph` or `%if.end.loopexit`. PHI-carried values such as `%d.050` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `polly.preload.begin:`, `br i1 false, label %polly.start, label %for.body.14.lr.ph`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -verify-dom-info '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 2 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
