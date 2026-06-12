# Research: sources/llvm-project/polly/test/CodeGen/reduction_2.ll

## Purpose
`reduction_2.ll` is a Polly CodeGen LLVM IR regression test for reduction and reduction-like scalar/memory dependences. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-invariant-load-hoisting=true '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s --allow-empty`. Source comments describe: int main () { int i; int A[N]; The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `main`.
- External declarations/intrinsics: `llvm.memset.p0.i64`.
- Global objects: none found.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `calls`, `integer comparisons`, `integer adds`, `stack allocations`.
- Memory/scalar references observed in loads, stores, or GEPs: `%arrayidx9`, `%arrayidx15`, `%arrayidx28`, `%arrayidx33`, `%arrayidx`, `%arrayidx3`, `%arrayidx5`, `%arrayidx20`, `%A`, `%arraydecay1`, `%arraydecay2`, `%RED`, plus 3 more.
- Polly-facing pass/options surface: passes `polly-custom<ast>` with options/tools `-polly-invariant-load-hoisting=true`, `-polly-print-ast`, `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: The file is sensitive to how Polly detects reductions and decides whether independent blocks can be generated.

## Control Flow
The block graph begins at `entry` and visits `for.cond`, `for.body`, `for.inc`, `for.end`, `if.then`, `if.end`. Loop/region-shaped labels include `for.cond`, `for.body`, `for.inc`, `for.end`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%exitcond` to `%for.body` or `%for.end`; condition `%cmp35` to `%if.then` or `%if.end`. PHI-carried values such as `%indvar`, `%retval.0` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as `llvm.memset.p0.i64`.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK-NOT` prefixes and samples expected output such as `for (int c0 = 0; c0 <= 1018; c0 += 1)`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-invariant-load-hoisting=true '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s --allow-empty`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 1 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
