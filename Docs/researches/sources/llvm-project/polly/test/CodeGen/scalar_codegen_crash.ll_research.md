# Research: sources/llvm-project/polly/test/CodeGen/scalar_codegen_crash.ll

## Purpose
`scalar_codegen_crash.ll` is a Polly CodeGen LLVM IR regression test for scalar value modeling, scalar writes, and scalar expansion in generated code. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. Source comments describe: This test cases used to crash the scalar code generation. Check that we can generate code for it. The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `maskgen`.
- External declarations/intrinsics: none found.
- Global objects: `endposition`, `Bit`, `Init`.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `@Init`, `%arrayidx330`, `@endposition`, `@Bit`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.body`, `for.end.310`, `for.body.328.lr.ph`, `for.body.328`, `for.cond.347.preheader`, `if.end.471`. Loop/region-shaped labels include `for.body`, `for.end.310`, `for.body.328.lr.ph`, `for.body.328`, `for.cond.347.preheader`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `undef` to `%for.end.310` or `%for.body`; condition `false` to `%for.cond.347.preheader` or `%for.body.328.lr.ph`; condition `%exitcond14` to `%for.cond.347.preheader` or `%for.body.328`. PHI-carried values such as `%indvars.iv546`, `%2` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `polly.start`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
