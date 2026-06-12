# Research: sources/llvm-project/polly/test/CodeGen/test-invalid-operands-for-select.ll

## Purpose
`test-invalid-operands-for-select.ll` is a Polly CodeGen LLVM IR regression test for select instructions in SCoP expressions or base-pointer discovery. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`. Source comments describe: Check that we do not crash as described here: http://llvm.org/PR21167 In case the piecewise affine function used to create an isl_ast_expr had empty cases (e.g., with contradicting constraints on the The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `dradb4`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%ido`, `%l1`, `%cc`, `%ch`, `%wa1`, `%wa3`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `select expressions`, `integer comparisons`, `floating-point adds`, `integer adds`, `multiplication`.
- Memory/scalar references observed in loads, stores, or GEPs: `%wa3`, `%ch`, `%arrayidx143`, `%arrayidx180`, `%arrayidx191`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `if.end`, `for.cond45.preheader`, `for.body47`, `for.body53.lr.ph`, `for.body53`, `for.inc096`, `for.end198`, `L105`. Loop/region-shaped labels include `for.cond45.preheader`, `for.body47`, `for.body53.lr.ph`, `for.body53`, `for.inc096`, `for.end198`, `for.end256`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `undef` to `%for.end256` or `%if.end`; condition `undef` to `%L105` or `%for.cond45.preheader`; condition `undef` to `%for.body47` or `%for.end198`. PHI-carried values such as `%t7.014`, `%i.013` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `polly.split_new_and_old`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 10 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
