# Research: sources/llvm-project/polly/test/CodeGen/run-time-condition.ll

## Purpose
`run-time-condition.ll` is a Polly CodeGen LLVM IR regression test for runtime-condition and assumption generation. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`. Source comments describe: The trivial case, no run-time checks required. The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `run-time-condition`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`, `%B`.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%B`, `%arrayidx13`, `%A`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: Runtime checks are central: the generated guard must be placed so it executes only when needed and references all SCEV parameters safely.

## Control Flow
The block graph begins at `entry` and visits `for.cond`, `for.body`, `for.end`. Loop/region-shaped labels include `for.cond`, `for.body`, `for.end`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%cmp` to `%for.body` or `%for.end`; condition `true` to `%polly.start` or `%for.cond`. PHI-carried values such as `%indvar` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `polly.split_new_and_old:`, `br i1 true, label %polly.start, label %for.cond`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 2 CHECK line(s), 1 function definition(s), and 4 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
