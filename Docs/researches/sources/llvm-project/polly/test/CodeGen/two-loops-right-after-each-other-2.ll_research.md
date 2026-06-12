# Research: sources/llvm-project/polly/test/CodeGen/two-loops-right-after-each-other-2.ll

## Purpose
`two-loops-right-after-each-other-2.ll` is a Polly CodeGen LLVM IR regression test for Polly regression behavior captured by this LLVM IR test. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `intrapred_luma`.
- External declarations/intrinsics: none found.
- Global objects: `img`.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer adds`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `@img`, `%arrayidx283`, `%arrayidx313`, `%arrayidx289`, `%arrayidx322`, `%PredPel`, `%arrayidx282`, `%0`, `%arrayidx312`, `%2`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.body`, `for.body.262`, `for.body.280`, `for.end.298`, `for.body.310`, `for.end.328`. Loop/region-shaped labels include `for.body`, `for.body.262`, `for.body.280`, `for.end.298`, `for.body.310`, `for.end.328`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `undef` to `%for.body` or `%for.body.262`; condition `false` to `%for.body.280` or `%for.end.298`; condition `false` to `%for.body.310` or `%for.end.328`. PHI-carried values such as `%indvars.iv66`, `%indvars.iv` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `polly.merge_new_and_old:`, `merge = phi`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 2 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
