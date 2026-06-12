# Research: sources/llvm-project/polly/test/CodeGen/single_loop.ll

## Purpose
`single_loop.ll` is a Polly CodeGen LLVM IR regression test for single-loop SCoP detection and code generation. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s`. Source comments describe: int main () { int i; int A[N]; The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `main`.
- External declarations/intrinsics: `llvm.memset.p0.i64`.
- Global objects: none found.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `calls`, `integer comparisons`, `integer adds`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx13`, `%arrayidx`, `%A`.
- Polly-facing pass/options surface: passes `polly-custom<ast>` with options/tools `-polly-print-ast`, `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: The loop-bound variant in the filename is the core fixture: Polly must generate equivalent control flow for zero, one, parameterized, signed-int, and 64-bit limit cases.

## Control Flow
The block graph begins at `entry` and visits `for.cond`, `for.body`, `for.inc`, `for.end`, `for.cond5`, `for.body9`, `if.then`, `if.end`. Loop/region-shaped labels include `for.cond`, `for.body`, `for.inc`, `for.end`, `for.cond5`, `for.body9`, `for.inc07`, `for.end20`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%exitcond` to `%for.body` or `%for.end`; condition `%cmp7` to `%for.body9` or `%for.end20`; condition `%cmp15` to `%if.then` or `%if.end`. PHI-carried values such as `%indvar1`, `%indvar`, `%retval.0` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as `llvm.memset.p0.i64`.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `for (int c0 = 0; c0 <= 1023; c0 += 1)`, `Stmt_for_body(c0);`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 2 CHECK line(s), 1 function definition(s), and 12 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
