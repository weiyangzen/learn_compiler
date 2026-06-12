# Research: sources/llvm-project/polly/test/CodeGen/unpredictable-loop-unsynthesizable.ll

## Purpose
`unpredictable-loop-unsynthesizable.ll` is a Polly CodeGen LLVM IR regression test for unpredictable or unsynthesizable loop conditions. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -disable-output < %s`. Source comments describe: The loop for.body is a scop with invariant load hoisting, but does not terminate predictably for ScalarEvolution. The scalar %1 therefore is not synthesizable using SCEVExpander. We therefore must have Stmt_for_end_loopexit The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `copy_buffer`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%bs`.
- Important IR constructs: `PHI nodes`, `loads`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%buf_byte_idx5.phi.trans.insert`, `%bs`.
- Polly-facing pass/options surface: passes `polly-custom<scops>`, `polly<no-default-opts>` with options/tools `-polly-stmt-granularity=bb`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.body`, `for.end.loopexit`, `cleanup`. Loop/region-shaped labels include `for.body`, `for.end.loopexit`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `undef` to `%for.body` or `%cleanup`; condition `%cmp6` to `%for.body` or `%for.end.loopexit`. PHI-carried values such as `%indvars.iv28`, `%retval.0` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`, `[p_0_loaded_from_bs] -> { Stmt_for_body[i0] -> MemRef_bs[11] };`, `Execution Context: [p_0_loaded_from_bs] -> {  :  }`, `[p_0_loaded_from_bs] -> { Stmt_for_body[0] : p_0_loaded_from_bs >= 0 };`, `[p_0_loaded_from_bs] -> { Stmt_for_body[i0] -> [0, 0] };`, plus 7 more.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -disable-output < %s`, and require the expected exit status plus FileCheck match.
- The file contains 2 RUN line(s), 23 CHECK line(s), 1 function definition(s), and 4 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
