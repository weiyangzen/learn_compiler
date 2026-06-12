# Research: sources/llvm-project/polly/test/CodeGen/simple_nonaffine_loop.ll

## Purpose
`simple_nonaffine_loop.ll` is a Polly CodeGen LLVM IR regression test for Polly regression behavior captured by this LLVM IR test. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-allow-nonaffine -disable-output < %s | FileCheck %s`. Source comments describe: int main() { int A[1024*1024]; The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `main`.
- External declarations/intrinsics: `printf`, `rand`.
- Global objects: `.str`.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `calls`, `signed remainder`, `integer comparisons`, `integer adds`, `multiplication`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx4`, `%arrayidx`, `%A`.
- Polly-facing pass/options surface: passes `polly-custom<ast>` with options/tools `-polly-print-ast`, `-polly-allow-nonaffine`, `%loadNPMPolly`, `opt`, `FileCheck`.

## Control Flow
The block graph begins at `entry` and visits `entry.split`, `for.body`, `for.end`. Loop/region-shaped labels include `for.body`, `for.end`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%exitcond` to `%for.body` or `%for.end`. PHI-carried values such as `%0` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as `printf`, `rand`.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `for (int c0 = 0; c0 <= 1023; c0 += 1)`, `Stmt_for_body(c0);`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-allow-nonaffine -disable-output < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 2 CHECK line(s), 1 function definition(s), and 4 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
