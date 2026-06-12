# Research: sources/llvm-project/polly/test/CodeGen/scev_expansion_in_nonaffine.ll

## Purpose
`scev_expansion_in_nonaffine.ll` is a Polly CodeGen LLVM IR regression test for ScalarEvolution expressions and their expansion/reuse by Polly. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s | FileCheck %s`. Source comments describe: bugpoint-reduced testcase of MiBench/consumer-lame/quantize-pvt.c from the test-suite. It features a SCEV that is used in two BasicBlock within a non-affine The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `iteration_init`.
- External declarations/intrinsics: none found.
- Global objects: `convert_mdct`, `reduce_sidechannel`.
- Function parameters and symbolic inputs: `%gfp`, `%l3_side`, `%l3_enc`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `multiplication`.
- Memory/scalar references observed in loads, stores, or GEPs: `%mode_gr`, `%stereo`, `%block_type`, `%scevgep`, `%resvDrain`, `@convert_mdct`, `@reduce_sidechannel`, `%sfb_lmax`, `%sfb_smax`, `%sfb_smax112`, `%l3_side`, `%gfp`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `-polly-invariant-load-hoisting=true`, `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: ScalarEvolution expansion is central: expressions must be materialized in blocks that dominate their uses and remain valid after Polly rewrites the SCoP.

## Control Flow
The block graph begins at `entry` and visits `for.cond.98.preheader`, `for.cond.120.preheader`, `for.body.101`, `if.then.110`, `if.else`, `for.inc.114`, `for.inc.117`. Loop/region-shaped labels include `for.cond.98.preheader`, `for.cond.120.preheader`, `for.body.101`, `for.inc.114`, `for.inc.117`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%cmp95.145` to `%for.cond.98.preheader` or `%for.cond.120.preheader`; condition `%cmp99.143` to `%for.body.101` or `%for.inc.117`; condition `%cmp108` to `%if.then.110` or `%if.else`. PHI-carried values such as `%indvars.iv157`, `%indvars.iv155` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK-LABEL`, `CHECK` prefixes and samples expected output such as `polly.stmt.if.then.110:`, `%[[R1_1:[0-9]*]] = mul nuw nsw i64 %polly.indvar[[R0_1:[0-9]*]], 120`, `store i32 0, ptr %scevgep[[R1_2]], align 8`, `polly.stmt.if.else:`, `%[[R2_1:[0-9]*]] = mul nuw nsw i64 %polly.indvar[[R0_1]], 120`, plus 1 more.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 8 CHECK line(s), 1 function definition(s), and 8 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
