# Research: sources/llvm-project/polly/test/CodeGen/reggen_domtree_crash.ll

## Purpose
`reggen_domtree_crash.ll` is a Polly CodeGen LLVM IR regression test for dominator-tree preservation around generated regions. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-parallel -S < %s | FileCheck %s`. Source comments describe: This test is added to verify if the following IR does not crash on using different Dominator Tree when using polly parallel flag. ModuleID = '<stdin>' The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `ham`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%arg`, `%arg1`, `%arg2`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%getelementptr`, `%arg`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `-polly-parallel`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `bb` and visits `bb3`, `bb4`, `bb6`, `bb7`, `bb8`, `bb11`. Key branches route condition `%arg2` to `%bb7` or `%bb6`; condition `%icmp` to `%bb4` or `%bb8`; condition `%icmp10` to `%bb3` or `%bb11`. PHI-carried values such as `%phi`, `%phi5` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `define ptr @ham(ptr %arg, i64 %arg1, i1 %arg2)`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-parallel -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
