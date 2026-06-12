# Research: sources/llvm-project/polly/test/CodeGen/two-scops-in-row.ll

## Purpose
`two-scops-in-row.ll` is a Polly CodeGen LLVM IR regression test for Polly regression behavior captured by this LLVM IR test. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-ignore-aliasing -disable-output < %s | FileCheck %s -check-prefix=SCALAR; opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-ignore-aliasing -disable-output < %s`. Source comments describe: SCALAR: if ( SCALAR: { SCALAR: Stmt_for_1(0); The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `foo`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `memory fences`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%Scalar0`, `%arrayidx.1`, `%A`.
- Polly-facing pass/options surface: passes `polly-custom<ast>`, `polly<no-default-opts>` with options/tools `-polly-print-ast`, `-polly-ignore-aliasing`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `for.0`, `for.1.preheader`, `for.1`, `end`. Loop/region-shaped labels include `for.0`, `for.1.preheader`, `for.1`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `false` to `%for.0` or `%for.1.preheader`; condition `%cmp.1` to `%for.1` or `%end`. PHI-carried values such as `%indvar.1` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- No explicit FileCheck patterns are embedded; the test is mainly a crash/no-crash or pass-existence signal.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-ignore-aliasing -disable-output < %s | FileCheck %s -check-prefix=SCALAR; opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-ignore-aliasing -disable-output < %s`, and require the expected exit status plus FileCheck match.
- The file contains 2 RUN line(s), 0 CHECK line(s), 1 function definition(s), and 5 labeled block(s).
- Because explicit CHECK patterns are absent, the most important signal is that the Polly pass pipeline completes without crashing or assertion failure.
