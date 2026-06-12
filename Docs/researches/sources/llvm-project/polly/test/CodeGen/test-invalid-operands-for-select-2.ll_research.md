# Research: sources/llvm-project/polly/test/CodeGen/test-invalid-operands-for-select-2.ll

## Purpose
`test-invalid-operands-for-select-2.ll` is a Polly CodeGen LLVM IR regression test for select instructions in SCoP expressions or base-pointer discovery. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -verify-loop-info < %s | FileCheck %s`. Source comments describe: Check that we do not crash as described here: http://llvm.org/bugs/show_bug.cgi?id=21167 Function Attrs: nounwind uwtable The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `kernel_fdtd_apml`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%cxm`, `%cym`, `%Bza`, `%Hz`, `%czp`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx75`, `%arrayidx105`, `%arrayidx214`, `%arrayidx435`, `%Bza`, `%czp`, `%Hz`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.cond4.preheader`, `for.cond7.preheader`, `for.body9`, `for.end`, `for.inc449`, `for.end451`. Loop/region-shaped labels include `for.cond4.preheader`, `for.cond7.preheader`, `for.body9`, `for.end`, `for.inc449`, `for.end451`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `false` to `%for.cond4.preheader` or `%for.end451`; condition `%cmp55` to `%for.cond7.preheader` or `%for.inc449`; condition `%cmp81` to `%for.body9` or `%for.end`. PHI-carried values such as `%iz.08`, `%iy.06`, `%ix.02` connect preheader, body, and exit state.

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
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -verify-loop-info < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
