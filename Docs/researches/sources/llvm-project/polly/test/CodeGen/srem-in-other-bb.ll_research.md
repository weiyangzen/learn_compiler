# Research: sources/llvm-project/polly/test/CodeGen/srem-in-other-bb.ll

## Purpose
`srem-in-other-bb.ll` is a Polly CodeGen LLVM IR regression test for signed remainder expansion outside the defining block. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. Source comments describe: void pos(float *A, long n) { for (long i = 0; i < 100; i++) A[n % 42] += 1; The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `pos`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`, `%n`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `signed remainder`, `integer comparisons`, `floating-point adds`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%tmp.s2a`, `%tmp3`, `%A`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `bb` and visits `bb1`, `bb2`, `bb3`, `bb6`, `bb8`. Key branches route condition `%exitcond` to `%bb2` or `%bb8`. PHI-carried values such as `%i.0` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK`, `CHECK-NEXT` prefixes and samples expected output such as `polly.stmt.bb2:`, `store i64 %p_tmp, ptr %tmp.s2a`, `polly.stmt.bb3:`, `%tmp.s2a.reload = load i64, ptr %tmp.s2a`, `%p_tmp3 = getelementptr inbounds float, ptr %A, i64 %tmp.s2a.reload`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 6 CHECK line(s), 1 function definition(s), and 6 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
